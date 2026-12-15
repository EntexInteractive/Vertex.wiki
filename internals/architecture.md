# Architecture

Vertex is a central server and thin clients. The server is stateless: everything durable lives in PostgreSQL and S3,
so any instance can serve any request and you scale by adding instances.

```text
 vx / GUI / VertexMirror / vx-bench                   ┌──────────────┐
 ┌───────────────────────────┐   gRPC-Web + REST      │ Vertex server │ × N (stateless)
 │ Vertex.Core.Client         │ ──────────────────────▶│  ASP.NET Core │
 │  .vx/ config + SQLite index│ ◀── event stream ──────│               │
 │  scanner, locks, ignore    │                        └──┬─────┬────┬─┘
 │ Vertex.Core                │                           │     │    │
 │  FastCDC, zstd, gRPC client│              metadata ────┘     │    └──── chunk bytes
 └───────────────────────────┘                  ▼              ▼            ▼
                                          PostgreSQL         Redis      S3 bucket
                                  (projects, revisions,  (cache, wake-  (chunks/ab/cd/<sha256>)
                                   locks, events, users,  ups, counters;
                                   content index)         optional)
```

## Projects in the solution

| Project              | Role                                                                                      |
|----------------------|-------------------------------------------------------------------------------------------|
| `Vertex.Server`      | ASP.NET Core server. REST controllers + gRPC services, PostgreSQL, Redis, S3 chunk store. |
| `Vertex.Cli`         | The `vx` client (Spectre.Console.Cli).                                                    |
| `Vertex.Core`        | Shared by all executables: models, client interfaces, chunking (FastCDC) and zstd codec.  |
| `Vertex.Core.Client` | Client-side workspaces: `.vx/` config, SQLite index, scanner, `.vxignore` rules.          |
| `Vertex.Agent`       | Background device agent (Windows Service / systemd), planned as the CI build agent.        |
| `Vertex.Web`         | React + TypeScript + Vite UI, served by the server and embedded in the GUI.               |
| `Vertex.Gui`         | Photino desktop host for the web UI.                                                      |
| `Vertex.Tests`       | `vx-bench`: load benchmarks that drive a real deployment through the client interfaces.    |
| `Vertex.Mirror`      | `VertexMirror`: hosted two-way mirror between a Vertex branch and git (GitHub App) / p4.   |

## Where state lives

| State | Where | Why |
|---|---|---|
| History, branches, heads, locks, users, access | PostgreSQL | Transactions: a submit, its lock check and its event commit together or not at all. |
| Which chunks and files exist (content index) | PostgreSQL (`files.chunks`, `files.manifests`) | One query answers "which of these 16,000 ids are missing?"; S3 has no cheap bulk existence check. |
| Chunk bytes | S3 | Cheap, durable, effectively unlimited. Immutable objects keyed by their own hash. |
| Cached rows, counters, cross-instance wake-ups | Redis (optional) | Everything there can be rebuilt; losing it only costs speed. |
| Working files, stat cache, lock mirror | The client's workspace (`.vx/`) | Workspaces hold files, never history. |

## The wire protocol

Clients always speak **gRPC-Web** (`BaseInterface` wraps `GrpcWebHandler`), even though the server also accepts
native gRPC. Some proxies, notably Cloudflare Tunnel, strip HTTP/2 trailers, and native gRPC puts its status in a
trailer. gRPC-Web puts it in the body, so it works through anything that forwards HTTP.

gRPC-Web can't stream from client to server, so uploads are **unary batches**: `UploadChunks` carries at most 4 MB of
raw chunk data per call, and the client runs several calls in parallel. Downloads use server streaming
(`DownloadChunks`). Limits shared by both sides live in `Vertex.Core/Net/FileTransferLimits.cs`.

Contracts live in `Vertex.Server/Protos/`:

- `Files.proto`: content transfer (`FindMissingFiles`, `FindMissingChunks`, `UploadChunks`, `SubmitFiles`,
  `GetManifest`, `DownloadChunks`), revisions (`Submit`, `GetHeadChanges`, `GetRevisions`, `GetRevisionChanges`,
  `Merge`) and locks (`Lock`, `Unlock`, `GetLockEvents`).
- `Events.proto`: the project event stream (`EventFeed.Subscribe`).

Simpler resources (projects, branches, users, groups, access, login) are REST controllers under `/api/v1/`.

## A submit, end to end

1. **Scan** (client): compare the folder with `.vx/index`, re-hashing only files whose size or timestamp changed.
   See [Workspaces](workspaces.md).
2. **Chunk** (client): split each changed file with FastCDC and hash every chunk; the file id is a hash of the chunk
   list. See [Storage](storage.md).
3. **Find missing** (server, PostgreSQL): `FindMissingFiles`, then `FindMissingChunks` for files the server lacks.
4. **Upload** (server, S3): only missing chunks, zstd-compressed, in parallel 4 MB batches. The server verifies each
   chunk's hash before storing it.
5. **Commit manifests** (server, PostgreSQL): `SubmitFiles` records each new file's chunk list.
6. **Submit** (server, PostgreSQL): one transaction locks the project's counters row, checks every file against the
   head (out of date?) and the locks (held by someone else?), writes the revision, its changes and the new head,
   releases the submitter's locks, and appends events. See [History and revisions](history.md).
7. **Notify** (server, Redis): after commit, other instances are woken and push the events to subscribed clients.
   See [Events](events.md).
8. **Merge chain** (server): if the branch has a merge target, the server merges onward, hop by hop.

Steps 3 to 5 happen before the transaction in step 6, so slow uploads never hold a project's write lock.

## Design rules

- **Avoid work rather than speed it up.** Stat cache over re-hashing, chunk dedup over re-uploading, one directory
  listing over per-file calls, batched RPCs over chatty ones, one query for many ids.
- **The server stays stateless.** Nothing an instance knows is required by another; caches can be dropped at any
  time.
- **One transaction per state change, events inside it.** Every change other parts may react to appends a project
  event in the same transaction, and notifies after commit. No per-feature polling or journals.
- **Configuration only from `VX_*` variables**, validated together at startup.
