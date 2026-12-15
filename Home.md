Vertex is centralized source control for games and other big-file projects: Perforce's model (central history, file
locking, large binaries), git's ease of use, and a stateless server that scales out. New here? Start with
[Getting started](Getting-Started).

## Using Vertex

| Page | What's in it |
|---|---|
| [Getting started](Getting-Started) | Run a server, install `vx`, and submit your first revision. |
| [Concepts](Concepts) | Projects, workspaces, branches, revisions, and locks, with a git and Perforce comparison. |
| [Command reference](Commands) | Every `vx` command and option. |
| [File locking](Locking) | How files lock automatically when you change them, and how others see it. |
| [Branching and merging](Branching-and-Merging) | Branches, `vx checkout`, `vx merge`, conflicts and merge chains. |
| [Ignore rules](Ignore-Rules) | `.vxignore` syntax and templates. |
| [Users and permissions](Permissions) | Access levels, groups, visibility and logins. |
| [Best practices](Best-Practices) | How to set up projects, branches, access and a server. |

## Running a server

| Page | What's in it |
|---|---|
| [Deploying the server](Deployment) | Docker images, standalone builds, upgrades, reverse proxies and a deployment checklist. |
| [Configuration](Configuration) | Every `VX_*` environment variable, S3 credentials and Redis. |
| [Monitoring](Monitoring) | Prometheus metrics, suggested alerts and exporters. |
| [Performance tuning](Performance) | Per-project write limits, PostgreSQL on ZFS, transfer memory and scaling out. |

## Tools

| Page | What's in it |
|---|---|
| [Benchmarking](Benchmarking) | `vx-bench`: load-test a deployment the way real clients use it. |
| [Mirroring](Mirroring) | `VertexMirror`: keep Vertex branches in step with git (a GitHub App) or Perforce, both ways, and import existing history. |

## How Vertex works

| Page | What's in it |
|---|---|
| [Architecture](Architecture) | The pieces, where state lives, the wire protocol, and a submit end to end. |
| [Storage](Storage) | Content-addressed chunks: FastCDC, SHA-256 ids, zstd, S3 and the content index. |
| [Workspaces](Workspaces) | `.vx/`, the SQLite index, the stat cache and how sync works. |
| [History and revisions](History) | Revision tables, submit checks, and why writes serialize per project. |
| [Events](Events) | The project event journal, live push to clients, and server-side handlers. |
| [Caching](Caching) | Memory and Redis caching, invalidation, and what's never cached. |

## Contributing

See [CONTRIBUTING.md](https://github.com/EntexInteractive/Vertex/blob/main/CONTRIBUTING.md) for the development setup and workflow. When a change affects users (a
command, an option, a setting, a metric), update the matching page here in the same pull request.