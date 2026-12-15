# Performance tuning

Most of a Vertex server's limits come from three things: how fast PostgreSQL can commit, how much memory each
instance has for transfers, and how fast S3 answers. This page explains each one and what to change.

## Writes serialize per project

Every write to a project (a submit, a merge, a batch of lock changes) first locks that project's row in
`projects.counters` and holds it until the transaction commits. That's what makes revision numbers gapless, history
linear, and a submit's lock check exact. It also means **a project does at most one write transaction per commit
latency**. If a commit takes 5 ms, one project tops out around 200 writes a second, however many instances you run.

Vertex softens this in two ways:

- Lock and unlock requests that arrive together for a project are combined into one transaction with one commit
  (`vertex_project_writes_batch` shows how many). Fifty artists saving at once cost a handful of commits.
- Work done while holding the row is kept to a minimum: statements are batched into as few round trips as possible,
  and nothing slow (S3, other services) is called inside the transaction. Content is uploaded before the submit
  starts.

Different projects don't block each other. Watch `vertex_project_lock_wait_seconds`: if it climbs, look at
`vertex_project_lock_held_seconds` and `vertex_db_commit_seconds`. When the commit is most of the hold time, the
database's storage is the limit, and the fix is faster synchronous writes (below), not more server instances.

## PostgreSQL on ZFS

Every commit is a synchronous write. On ZFS without a separate log device (SLOG), that write goes to the main pool and
costs milliseconds to tens of milliseconds, and `vertex_db_commit_seconds` shows it. Writes to one project run one
transaction at a time, so that cost caps each project's write rate (Vertex combines concurrent lock requests to
soften it). To make commits fast:

- Add a SLOG on a fast SSD with power-loss protection (`zpool add <pool> log <device>`). This is the big one.
- Give PostgreSQL its own dataset: `recordsize=16K`, `compression=lz4`, `atime=off`, `logbias=latency`.
- In `postgresql.conf`: `full_page_writes = off` (safe on ZFS, which never writes a page partially),
  `wal_init_zero = off` and `wal_recycle = off`.
- Put the S3 store's data on a separate dataset (`recordsize=1M`), so its object writes don't queue with commits.

On other file systems the same principle holds: put PostgreSQL's WAL on storage with low-latency, power-safe
synchronous writes (an enterprise SSD or NVMe with power-loss protection). Don't turn off `fsync` or
`synchronous_commit` to get there; a crash would then lose submitted revisions.

## Transfer slots and memory

Each instance limits how many chunks it holds in memory at once, across all transfers (`TransferBudget`). It reserves
a quarter of the memory available to the process (the container limit in Kubernetes) for chunk buffers, at about
8 MB per slot (a compressed chunk plus its decompressed copy), between 4 and 512 slots. The log prints the number at
startup:

```text
Transfer budget: 127 concurrent chunks (4096 MB available memory)
```

When all slots are busy, a transfer waits for one before reading its next chunk. That stops reading the gRPC stream
and lets HTTP/2 flow control push back on the client, so a burst slows down instead of getting the instance
OOM-killed. If no slot frees up within 30 s, the call fails with `RESOURCE_EXHAUSTED` so the client can retry,
possibly against a less busy instance.

- Long `vertex_transfer_budget_wait_seconds` with slow transfers: the instance is at its limit. Give it more memory or
  add instances.
- Slow transfers without waits: S3 itself is slow. Check `vertex_storage_duration_seconds` and the S3 host's disks.

## Content index instead of S3 lookups

Which chunks and files the server stores is indexed in PostgreSQL (`files.chunks`, `files.manifests`), not discovered
by asking S3. "Which of these 16,000 chunks are missing?" is one query, and positive answers are cached in memory
for up to 10 minutes. S3 is only touched to read or write chunk bytes, and by garbage collection to delete them.

Garbage collection runs weekly by default and costs one pass over `revisions.head`, `revisions.changes` and the live
manifests: about 5 s and a flat ~200 MB on the instance that runs it for 500,000 live files. Uploads pay one extra
indexed query per `UploadChunks` call to refuse content that's being deleted. See
[Storage](../internals/storage.md).

## Caching

Hot reads (projects, branches, access levels, tokens, head revisions, the latest event number) are cached in memory,
then Redis, so most calls don't touch PostgreSQL. The no-change path of a one-off `vx status` lock check is answered
from Redis alone. Check `vertex_cache_lookups_total` for hit rates. See [Caching](../internals/caching.md).

## Database pool

Each instance keeps its own Npgsql pool (`Maximum Pool Size`, default 100, in `VX_POSTGRES_CONNECTION`). A full pool
shows up as `Unavailable` errors naming the pool. Before raising it, check commit latency: requests holding
connections while they wait on slow commits fill any pool. Keep the sum across instances under PostgreSQL's
`max_connections`.

## Scaling out

Instances are stateless, so add them behind a load balancer for more transfer bandwidth, CPU for event fan-out, and
transfer memory. With more than one instance, run Redis: it carries the wake-ups that make one instance's events
reach clients connected to another right away (without it, instances check every 30 s). Per-project write throughput
doesn't grow with instances; it's set by commit latency.

## Measure it

Use [`vx-bench`](../tools/benchmarking.md) against your deployment, with Prometheus scraping every 5 s, before and
after a change. The `team` profile shows what people feel; `standard` and `stress` find the ceiling.
