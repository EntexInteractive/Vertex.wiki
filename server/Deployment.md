A Vertex deployment is one or more stateless server instances in front of three services:

- **PostgreSQL** (required): projects, branches, revisions, locks, users, events, and the index of stored content.
- **S3-compatible storage** (required): file content as compressed chunks. AWS S3, MinIO, RustFS and others work.
- **Redis** (optional, recommended): a shared cache and cross-instance wake-ups. Without it, each instance uses a
  memory-only cache and instances notice each other's events through 30 s checks.

Every instance can serve any request, so add instances behind a load balancer to scale out. See
[Architecture](Architecture).

## Docker images

Server images for `linux/amd64` and `linux/arm64` are published to the GitHub Container Registry and Docker Hub:

| Tag                 | What it is                                              |
|---------------------|---------------------------------------------------------|
| `stable`            | The latest release. Use this for real deployments.      |
| `1.2.0`             | A specific release.                                     |
| `latest`            | The latest build of `main`. May be unstable. Reports the last release plus commits since, e.g. `0.3.1+main.5`. |

```sh
docker pull ghcr.io/entexinteractive/vertex-server:stable
```

Configure it with the environment variables in [Configuration](Configuration). The repository's
`docker-compose.yml` is a complete working example (server, PostgreSQL, Redis and SeaweedFS, which creates the bucket)
with development credentials. To change them, copy `.env.example` to `.env`.

## Without Docker

Every [release](https://github.com/EntexInteractive/Vertex/releases/latest) also includes a self-contained server
for Windows, Linux and macOS (`VertexServer-<platform>`, e.g. `VertexServer-linux-x64.tar.gz`), with no .NET install
needed. Extract it, set the [environment variables](Configuration), and run `VertexServer`. You still need
PostgreSQL and S3-compatible storage; Redis is optional.

## Running from an IDE

To work on the server, start only the dependencies:

```sh
docker compose up -d postgres redis seaweedfs
```

Then set the variables in `Vertex.Server/Properties/launchSettings.json` (git-ignored) or with `dotnet user-secrets`.
[CONTRIBUTING.md](https://github.com/EntexInteractive/Vertex/blob/main/CONTRIBUTING.md#development-setup) lists the values for the compose stack.

## Database schema and upgrades

The server creates its database schema on first start and upgrades it automatically when you update the server; there
is no migration step. The schema is one script built into the server, written so every statement is safe to run
again. Before listening, the server runs it whenever it differs from the version the database last ran, in one
transaction, so an upgrade either completes or leaves the database as it was. Instances starting at once take turns
through a PostgreSQL advisory lock, and only the first does any work. Each run is recorded with the script's hash in
`public.schema_migrations`.

To upgrade the database ahead of a rollout without starting the server, run `VertexServer migrate` with the same
`VX_POSTGRES_CONNECTION`.

Columns and tables are dropped only one release after the code stops using them, so rolling back to the previous
release works against an upgraded database. Roll back one release at most.

## Behind a reverse proxy

Without TLS, the server speaks only clear-text HTTP/2 (h2c), which most proxies can't forward. When the server sits
behind a proxy or tunnel such as Cloudflare Tunnel, set `VX_TLS_CERT` and `VX_TLS_KEY` (an origin certificate is fine)
and have the proxy connect over HTTPS with HTTP/2 enabled. With TLS, the server serves HTTP/1.1 and HTTP/2 on the same
port.

Also set `VX_TRUSTED_PROXIES` to the proxy's address, unless it runs on the same machine (loopback is trusted). The
server limits failed logins per client address, and without it every client behind the proxy shares one address.
To check, run `vx info` from a client: `Client address` should show that client's public address, not the proxy's.

Clients always use gRPC-Web, which survives proxies that strip HTTP/2 trailers (Cloudflare Tunnel does). The server
accepts both gRPC-Web and native gRPC.

## Checklist for a real deployment

- Use the `stable` tag or a pinned version, not `latest`.
- Set a strong `VX_ADMIN_PASSWORD` for the first start, then create real admins (see
  [Users and permissions](Permissions#the-first-admin)).
- Terminate TLS at the server or at a proxy that speaks HTTP/2 to it, and set `VX_TRUSTED_PROXIES`.
- Run Redis as a pure cache, one per deployment (see [Configuration](Configuration#redis)).
- Turn on metrics with `VX_METRICS_PORT` and keep that port private (see [Monitoring](Monitoring)).
- Put PostgreSQL on storage with fast synchronous writes (see [Performance](Performance)).
- Back up PostgreSQL and the S3 bucket together (see [Best practices](Best-Practices#running-a-server)).
- Load-test it before people depend on it (see [Benchmarking](Benchmarking)).
