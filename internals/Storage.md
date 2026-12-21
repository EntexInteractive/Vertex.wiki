Vertex stores file content in a content-addressable store (CAS): content is split into chunks, each chunk is named by
the SHA-256 of its bytes, and the same bytes are stored once, whatever file, branch or project they appear in. This is
what makes big binary projects cheap to submit, branch and sync.

## Chunking with FastCDC

Fixed-size chunks would be ruined by an insert near the start of a file: every later boundary shifts, and nothing
deduplicates. Vertex uses **content-defined chunking** instead, so boundaries depend on nearby content. Inserting or
deleting bytes changes only the chunks around the edit; the rest of the file deduplicates against its earlier version.

The algorithm is Vertex's own implementation of [FastCDC](https://www.usenix.org/conference/atc16/technical-sessions/presentation/xia)
(`Vertex.Core/Storage/ContentChunker.cs`):

| Parameter | Value |
|---|---|
| Minimum chunk | 256 KB (no cut point is considered before it) |
| Average chunk | 1 MB |
| Maximum chunk | 4 MB (a chunk is cut here if no boundary was found) |
| Rolling hash | Gear hash: `hash = (hash << 1) + Gear[byte]` |
| Normalization | Level 2: a stricter mask (22 bits) before the average size, a looser one (18 bits) after, pulling sizes toward 1 MB |
| Mask bits | The hash's high bits, so each decision depends on the last 64 bytes |
| Gear table | 256 values from SplitMix64 with a fixed seed, deterministic on every platform |

Because the gear table and sizes are Vertex's own, its chunk boundaries don't match other FastCDC libraries. They are
part of the storage format: changing any of them changes every chunk id and file id, so they never change without a
new format version.

A file is read once, sequentially, through a pooled buffer: chunked and hashed in the same pass.

## Identifiers

- **Chunk id**: SHA-256 of the raw (uncompressed) chunk bytes.
- **File id**: SHA-256 over a domain tag (`vx-file-v1`) followed by each chunk's id and length, in order. It's a
  Merkle-style hash: anyone holding the chunk list (the **manifest**) can verify a file id without reading the
  content. Two files with the same bytes always have the same id.

Revisions, heads and the workspace index refer to files only by file id.

## Compression

Chunks are compressed with zstd at level 3 (`ChunkCodec`), using a managed port so the server image needs no native
libraries. Compression happens on the client before upload; the server stores and serves compressed bytes. Every
decompression checks the output length and SHA-256 against the chunk id, into a buffer sized from the declared length,
so corrupt or malicious input is caught and can't expand without limit.

## On the server

### S3: the bytes

Each chunk is one S3 object, keyed by its hash and sharded by prefix to spread S3's request load:

```text
chunks/ab/cd/abcd0123…   (the chunk id in lowercase hex)
```

Objects are immutable and keyed by their own content, so writes are idempotent and safe to repeat or race: two
clients uploading the same chunk at once both succeed and store the same bytes. Only
[garbage collection](#garbage-collection) deletes them. Manifests written before the content
index existed live under `manifests/` and are still read.

### PostgreSQL: the content index

Which chunks and manifests exist is recorded in PostgreSQL (`files.chunks`, `files.manifests`), not discovered by
asking S3. A request's whole id list is answered with one query, and each upload call records its chunks with one
commit. Positive answers are cached in each instance's memory for at most 10 minutes (an absolute expiry, so garbage
collection's waits can rely on it). Never check existence with one S3 call per id.

A revision may only point at stored content: `Submit` checks every file id against the manifest index, and refuses
with "run `vx submit` again" if an upload didn't finish.

## Uploading

`FilesInterface.UploadAsync` in `Vertex.Core`:

1. `FindMissingFiles` with every file id. Files the server already has (from any branch or project) are done: a
   renamed or copied 5 GB asset costs one id lookup.
2. `FindMissingChunks` with the chunk ids of the remaining files, in requests of up to 16,384 ids.
3. Missing chunks are read from disk, compressed, and grouped into `UploadChunks` requests of at most 4 MB raw. Several
   requests run in parallel (`--parallel`, default: the number of processors).
4. `SubmitFiles` commits each new file's manifest.

The server checks every received chunk's hash before storing it, and limits how many chunks it holds in memory at
once across all transfers ([transfer slots](Performance#transfer-slots-and-memory)), so a burst of
uploads slows down rather than exhausting memory.

### Retries

Every transfer call is safe to repeat (content is addressed by its hash), so `FilesInterface` retries the ones that
fail for a passing reason: the connection dropped, or the server answered `Unavailable` or `ResourceExhausted` (busy,
at transfer capacity, restarting). It tries each call up to 6 times, waiting 1, 2, 4, 8 and 16 seconds with jitter
between tries, about 30 seconds in all, then reports the last error. A broken download stream is retried for only the
chunks that hadn't arrived. A server error, a refusal or corrupt data is never retried. A submit or sync survives the
server restarting midway; the progress bar just pauses. `vx-bench` turns retries off (`MaxAttempts = 1`) so it reports
every failed call.

## Downloading

`FilesInterface.DownloadAsync`:

1. `GetManifest` for the file id; the client recomputes the file id from the manifest and rejects a mismatch.
2. If a previous version of the file is on disk, it is chunked and every chunk the new version shares is copied
   locally. Pulling a new version of a large asset only transfers the changed chunks.
3. The remaining chunks stream from `DownloadChunks` (at most 1,024 chunks or 64 MB per stream), each decompressed and
   verified.
4. The file is written to a temporary file (`<name>.vxtmp`, next to it) and moved into place only after every chunk
   has been verified, so an interrupted sync never leaves a half-written file under the real name.

An interrupted download keeps its `.vxtmp`. The next download of that file (running `vx sync` or `vx clone` again)
checks each chunk it needs at its offset in the temporary file and keeps the ones whose bytes hash to the chunk id,
then downloads the rest, so a sync stopped halfway through a 5 GB asset resumes instead of starting over. Workspaces
never treat a `.vxtmp` file as part of the workspace, whatever the ignore rules say.

## Garbage collection

Chunks are shared by every file, branch and project that contains the same bytes, and Vertex keeps no reference
counts, so nothing can be deleted the moment a branch or project goes away. Instead a background job
(`GarbageCollector`) runs every `VX_GC_INTERVAL_DAYS` (default 7) and does a mark and sweep with a grace period
(`VX_GC_GRACE_DAYS`, default 7). One instance runs it at a time, under a PostgreSQL advisory lock.

Content moves through stages, at most one per run: **live → condemned → (after the grace period) deleting → gone**.
With the defaults, content is deleted two to three weeks after the last revision referring to it goes away.

1. **Mark.** A file id is live if any row of `revisions.head` or `revisions.changes` names it: every branch of every
   project, all history, merges and upstream copies. The live file ids go into an unlogged scratch table
   (`files.gc_live_files`), then each live manifest is read and its chunk ids are binary-`COPY`d into
   `files.gc_live_chunks`. Manifests that only exist in S3 (written before the content index) are read from there and
   never deleted. If any live manifest can't be read, the run stops before deleting anything. A live id that isn't a
   SHA-256 content id (such as a checksum from before content-addressed storage) can't have a manifest, so it's
   counted in a warning and skipped, like a manifest that's missing everywhere. Memory use stays flat
   however large the repository: about 5 s for 500,000 live files and 1,000,000 chunk references.
2. **Rescue.** Condemned content that became live again (a server-side merge or branch reused an old file) is
   restored.
3. **Sweep.** Manifests condemned for longer than the grace period are deleted. Chunks condemned for longer than the
   grace period are marked `deleting`, the run waits 5 minutes, and then their S3 objects (batched `DeleteObjects`,
   1,000 keys per call) and rows are deleted.
4. **Condemn.** Unreferenced chunks and manifests stored before the grace period began are marked condemned.
   Recent uploads (`stored_at`) are never condemned, so content a client is in the middle of submitting is safe.

Each run is recorded in `files.gc_runs` (counts, raw bytes freed, error) and logs one summary line.

### Why it's safe alongside uploads

- Condemned content counts as **missing**: `FindMissingFiles`, `FindMissingChunks`, `SubmitFiles` and `Submit` all
  ignore it, so a client uploads it again, and that upload makes it live. Downloads still work until it's deleted.
- A client told "already stored" just before content was condemned has the whole grace period before anything is
  deleted, and every run recomputes what's live.
- `UploadChunks` refuses chunks in the `deleting` state with `Unavailable` ("being removed by garbage collection right
  now"; running the command again a few minutes later works), and fails any call that took over 2 minutes to reach
  the point of recording its chunks. The 5-minute wait before deleting objects is longer than both that limit and
  the existence cache can matter, so no upload can record a chunk whose object is about to disappear.

### What it doesn't collect

- S3 objects with no row in `files.chunks` (for example from a crash between storing an object and recording it).
  The collector never lists the bucket.
- Content any revision still refers to. Deleting files in a new revision keeps them in history; only deleting the
  branch or project frees their content.

## Verifying

`VertexServer verify` checks that every file a revision refers to can still be downloaded. Run it next to a running
server, with the same `VX_*` settings (in Docker: `docker exec vertex-server dotnet VertexServer.dll verify`). It
compares three things: what revisions need (the live set, computed exactly as garbage collection's mark phase), what
the content index says is stored, and what the bucket really holds (one listing, 1,000 objects per S3 call). It runs
under garbage collection's lock, so the two never overlap; if a collection is running, it says so and exits.

| Option | What it adds |
|---|---|
| (none) | Index and bucket checks. Changes nothing. About 4 s for 105,000 live files and 11,000 objects. |
| `--deep` | Downloads every live chunk and checks it decompresses to bytes matching its id (about 340 MB/s on the local stack: 6.1 GB in 18 s). |
| `--repair` | Fixes what it can without the original files (below). |

It exits 0 when every live file is intact, 1 when it found problems, and 2 when it couldn't run. Problems:

- A live chunk with no object in the bucket, or (`--deep`) whose object fails its hash: files using it can't be downloaded.
- A live chunk marked `deleting`: garbage collection would remove content in use.
- A live file with no manifest anywhere.
- A chunk in the index whose object is gone: an upload of that content would be skipped.

For each problem it lists the affected files: one line per branch head with how many it has and a few of their paths,
and how many revisions refer to them in history. It also reports, without counting them as problems, condemned
content that is in use again (the next collection restores it), live chunks in the bucket but not in the index (stored
before the index existed), and objects nothing refers to (garbage collection never removes those).

`--repair` deletes the index rows of missing and corrupt chunks and the manifests of the files using them, and indexes
live chunks found in the bucket but not in the index (after checking their hash). It never deletes objects. Content
that is really gone stays gone, but the next time anyone submits the same bytes, under any path, the upload stores
them again and every file using them downloads again. Restart the server first (or wait 10 minutes): running
instances remember for that long that the content was stored, and would skip the upload.

## Metrics

`vertex_transfer_chunks_total` and `vertex_transfer_files_total` by `result` (`new` or `deduplicated`) show how much
content clients didn't have to send. `vertex_storage_duration_seconds` shows S3 latency, and
`vertex_storage_cache_total` how often the in-memory cache answered an existence check. `vertex_gc_*` covers garbage
collection. See [Monitoring](Monitoring).

Uploads resume the same way without any temporary state: re-running `vx submit` asks the server which chunks it is
missing and skips the ones that already arrived.

## Code

- `Vertex.Core/Storage/ContentChunker.cs`, `ContentId.cs`, `ChunkCodec.cs`
- `Vertex.Core/Net/Interfaces/FilesInterface.cs`, `Vertex.Core/Net/FileTransferLimits.cs`
- `Vertex.Server/Files/FileTransferService.cs`, `FilesRepository.cs`, `GarbageCollector.cs`
- `Vertex.Server/Storage/S3ContentStore.cs`, `TransferBudget.cs`
