# Configuration

The server is configured entirely through environment variables. At startup, it validates them and exits with a list
of every missing or invalid setting, so a bad configuration fails fast with one message instead of one error at a
time.

## Environment variables

| Variable                 | Required | Default                    | Description                                                                                              |
|--------------------------|----------|----------------------------|----------------------------------------------------------------------------------------------------------|
| `VX_HTTP_PORT`           | No       | `5000`                     | Port the server listens on. Clear-text HTTP/2 only, unless TLS is configured below.                      |
| `VX_POSTGRES_CONNECTION` | **Yes**  | —                          | Npgsql connection string, e.g. `Host=postgres;Port=5432;Database=vertex;Username=...;Password=...`. Pool settings go here too: `Maximum Pool Size` (default 100, per instance), `Timeout` (seconds to wait for a free connection, default 15) and `Command Timeout` (default 30). Watch `db_client_connection_*` before raising them. |
| `VX_REDIS_CONNECTION`    | No       | `redis:6379`               | StackExchange.Redis connection string. The server uses a memory-only cache when Redis is unreachable. Run Redis as a pure cache: see below. |
| `VX_S3_ENDPOINT`         | No       | `https://s3.amazonaws.com` | S3 or S3-compatible endpoint URL (e.g. MinIO, RustFS). Path-style addressing is used.                    |
| `VX_S3_REGION`           | No       | `us-east-1`                | S3 region.                                                                                               |
| `VX_S3_BUCKET`           | No       | `vertex-storage`           | Bucket for file chunks and manifests.                                                                    |
| `VX_S3_ACCESS_KEY`       | No       | —                          | Static S3 access key. Set together with `VX_S3_SECRET_KEY`, or leave both unset.                         |
| `VX_S3_SECRET_KEY`       | No       | —                          | Static S3 secret key.                                                                                    |
| `VX_TLS_CERT`            | No       | —                          | PEM certificate file. With `VX_TLS_KEY`, enables TLS and serves both HTTP/1.1 and HTTP/2 on the port.    |
| `VX_TLS_KEY`             | No       | —                          | PEM private key file for `VX_TLS_CERT`.                                                                  |
| `VX_ADMIN_PASSWORD`      | No       | —                          | Creates the `admin` server admin on first start, while no users exist. Ignored afterwards. At least 8 characters. |
| `VX_TRUSTED_PROXIES`     | No       | —                          | Comma-separated addresses or CIDR ranges of proxies allowed to set `X-Forwarded-For`, e.g. `172.18.0.0/16`. Loopback is always trusted. |
| `VX_METRICS_PORT`        | No       | —                          | Serves Prometheus metrics on `/metrics` over plain HTTP on this port (e.g. `9464`). Off when unset. Must differ from `VX_HTTP_PORT`; don't expose it publicly. |
| `VX_GC_INTERVAL_DAYS`    | No       | `7`                        | How often garbage collection frees content no revision uses any more, in days (decimals allowed, e.g. `0.5`). `0` turns it off. See [Garbage collection](#garbage-collection). |
| `VX_GC_GRACE_DAYS`       | No       | `7`                        | How long unreferenced content is kept, and can still be brought back by an upload, before it's deleted, in days. At least `0.0105` (15 minutes). |

Standard ASP.NET Core variables such as `ASPNETCORE_ENVIRONMENT` also apply. `Development` enables Swagger and gRPC
reflection; don't use it in production.

## S3 credentials

When `VX_S3_ACCESS_KEY` and `VX_S3_SECRET_KEY` are unset, the AWS SDK default credential chain is used
(`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, EKS IRSA or pod identity, instance profile). In Kubernetes, prefer
workload identity, or load the keys from a Secret. Never commit keys to a compose file or image.

The server doesn't create the bucket, so create it first (the compose stack's `rustfs-init` does). The server reads,
writes and deletes objects (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, the last used by garbage collection
through batched `DeleteObjects` calls); it never lists them. Chunks are
stored under `chunks/` (sharded by hash prefix) and older manifests under `manifests/`; see
[Storage](../internals/storage.md).

## Garbage collection

Chunks are shared by every file, branch and project that contains the same bytes, so deleting a branch or project
frees nothing at once. A background job on the server finds content that no revision refers to and deletes it in
stages: a run marks it condemned, and a run at least `VX_GC_GRACE_DAYS` later deletes it, unless an upload or merge
used it again in the meantime. With the defaults, content is deleted two to three weeks after the last revision using
it goes away. Only one instance runs it at a time (a PostgreSQL advisory lock), runs are recorded in
`files.gc_runs`, and each run logs one summary line. See [Storage](../internals/storage.md#garbage-collection) and the
`vertex_gc_*` metrics in [Monitoring](monitoring.md).

Keep the grace period longer than the gap between your PostgreSQL and S3 backups (see
[Best practices](../best-practices.md#running-a-server)).

## Redis

Redis only holds values the server can rebuild (cached rows, counters, cross-instance wake-ups), so run it as a pure
cache: `redis-server --save "" --appendonly no --maxmemory 256mb --maxmemory-policy allkeys-lru`, as
`docker-compose.yml` does. Snapshots and append-only rewrites fork Redis and write the whole dataset to disk, which
on a busy host stalls everything sharing that disk. Give each deployment its own Redis (or its own database number),
since cache keys aren't namespaced per server.

Losing Redis never loses data. Without it, caches fall back to each instance's memory, and instances notice each
other's events through 30 s checks instead of right away. `vertex_redis_connected` shows the state. See
[Caching](../internals/caching.md).

## PostgreSQL connection pool

Each instance keeps its own pool (`Maximum Pool Size`, default 100). With several instances, make sure their pools
together stay under PostgreSQL's `max_connections`, or put PgBouncer in front in transaction mode. When calls fail
with `Unavailable` and the log names the pool, check `db_client_connection_*` metrics before raising the limit: a
full pool usually means slow commits, not too few connections (see [Performance](performance.md)).

## Adding a setting (contributors)

`Vertex.Server/ServerSettings.cs` is the only place that reads configuration. Add the variable there with its
validation, and add a row to the table above in the same pull request.
