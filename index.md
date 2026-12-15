# Vertex documentation

Vertex is centralized source control for games and other big-file projects: Perforce's model (central history, file
locking, large binaries), git's ease of use, and a stateless server that scales out. New here? Start with
[Getting started](getting-started.md).

## Using Vertex

| Page | What's in it |
|---|---|
| [Getting started](https://github.com/EntexInteractive/Vertex/wiki/Getting-Started) | Run a server, install `vx`, and submit your first revision. |
| [Concepts](https://github.com/EntexInteractive/Vertex/wiki/Concepts) | Projects, workspaces, branches, revisions, and locks, with a git and Perforce comparison. |
| [Command reference](commands.md) | Every `vx` command and option. |
| [File locking](locking.md) | How files lock automatically when you change them, and how others see it. |
| [Branching and merging](branching-and-merging.md) | Branches, `vx checkout`, `vx merge`, conflicts and merge chains. |
| [Ignore rules](ignore-rules.md) | `.vxignore` syntax and templates. |
| [Users and permissions](permissions.md) | Access levels, groups, visibility and logins. |
| [Best practices](best-practices.md) | How to set up projects, branches, access and a server. |

## Running a server

| Page | What's in it |
|---|---|
| [Deploying the server](server/deployment.md) | Docker images, standalone builds, upgrades, reverse proxies and a deployment checklist. |
| [Configuration](server/configuration.md) | Every `VX_*` environment variable, S3 credentials and Redis. |
| [Monitoring](server/monitoring.md) | Prometheus metrics, suggested alerts and exporters. |
| [Performance tuning](server/performance.md) | Per-project write limits, PostgreSQL on ZFS, transfer memory and scaling out. |

## Tools

| Page | What's in it |
|---|---|
| [Benchmarking](tools/benchmarking.md) | `vx-bench`: load-test a deployment the way real clients use it. |
| [Mirroring](tools/mirroring.md) | `VertexMirror`: keep Vertex branches in step with git (a GitHub App) or Perforce, both ways, and import existing history. |

## How Vertex works

| Page | What's in it |
|---|---|
| [Architecture](internals/architecture.md) | The pieces, where state lives, the wire protocol, and a submit end to end. |
| [Storage](internals/storage.md) | Content-addressed chunks: FastCDC, SHA-256 ids, zstd, S3 and the content index. |
| [Workspaces](internals/workspaces.md) | `.vx/`, the SQLite index, the stat cache and how sync works. |
| [History and revisions](internals/history.md) | Revision tables, submit checks, and why writes serialize per project. |
| [Events](internals/events.md) | The project event journal, live push to clients, and server-side handlers. |
| [Caching](internals/caching.md) | Memory and Redis caching, invalidation, and what's never cached. |

## Contributing

See [CONTRIBUTING.md](https://github.com/EntexInteractive/Vertex/blob/main/CONTRIBUTING.md) for the development setup and workflow. When a change affects users (a
command, an option, a setting, a metric), update the matching page here in the same pull request.