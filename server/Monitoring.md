Set `VX_METRICS_PORT` and point Prometheus at it; build dashboards and alerts in Grafana. The metrics come from
OpenTelemetry and are only served on that port, never on the public one:

```yaml
scrape_configs:
  - job_name: vertex
    static_configs:
      - targets: ["vertex-server:9464"]  # every server instance
```

## Health check

`GET /healthz` on the server's main port answers without logging in, for container health checks and load balancers:

| Answer | Status | Meaning |
|--------|--------|---------|
| `Healthy` | 200 | PostgreSQL and Redis both answer. |
| `Degraded` | 200 | Redis doesn't answer. The server keeps working without its cache, only slower. |
| `Unhealthy` | 503 | PostgreSQL doesn't answer: the server can't serve anything. |

Each request costs one `SELECT 1` and one Redis `PING`, and answers within 3 s. S3 isn't checked.

The Docker image runs it as its `HEALTHCHECK` (curl, every 30 s after a 60 s start period), so `docker ps` shows the
server as healthy or unhealthy and Compose can wait for it with `condition: service_healthy`. The check asks the
server on its own port (`VX_HTTP_PORT`) over whatever that port speaks (HTTP/2 without TLS, HTTPS when `VX_TLS_CERT`
is set). The image includes curl, so you can ask by hand too:

```sh
docker exec vertex-server curl -s --http2-prior-knowledge http://127.0.0.1:5000/healthz   # prints "Healthy"
docker exec vertex-server dotnet VertexServer.dll health    # same check; prints e.g. "200 Healthy", exits 1 when unhealthy
```

With TLS, use `curl -sk https://127.0.0.1:<port>/healthz`.

The health check doesn't look at stored content. `VertexServer verify` does: it checks that every file a revision
refers to is in the bucket (and with `--deep`, that it matches its hash), and exits 1 when something is missing. Run
it after restoring or moving storage, and from time to time (see [Storage](Storage#verifying)):

```sh
docker exec vertex-server dotnet VertexServer.dll verify    # add --deep to re-hash every chunk
```

## Vertex's metrics

Besides the standard ASP.NET Core (request durations per endpoint and gRPC method, Kestrel connections), .NET runtime
and Npgsql (query durations, pool usage) metrics, the server reports its own. Durations are histograms in seconds.

| Metric | What it tells you |
|---|---|
| `vertex_project_lock_wait_seconds` (by `operation`) | Time writes wait for their project. Writes in a project run one transaction at a time; this climbing is the first sign a project is near its write limit. |
| `vertex_project_lock_held_seconds`, `vertex_db_commit_seconds` (by `operation`: locks, submit) | How long each project transaction holds the project, and how much of that is the commit (the database's durable write). A project does at most one transaction per hold time; when the commit dominates, the database's storage is the limit (see [PostgreSQL on ZFS](Performance#postgresql-on-zfs)). |
| `vertex_project_writes_batch` | Lock and unlock requests that shared one transaction. Concurrent requests for a project are combined, so under load one commit covers many of them. |
| `vertex_events_delivery_delay_seconds` | Time from a change to it reaching a client's stream: how "live" locks and read-only flags really are. |
| `vertex_events_delivered_total`, `vertex_events_recorded_total` (by `type`) | Push volume. Delivered ≈ recorded × subscribers, the main CPU cost. |
| `vertex_event_streams`, `vertex_event_feeds` | Open streams and projects with live subscribers, per instance. |
| `vertex_events_handler_lag` (by `handler`) | How many events a server-side handler (builds, plugins) is behind. |
| `vertex_revisions_total`, `vertex_revisions_files` (histogram), `vertex_revisions_refused_total` (by `reason`) | Submits, their size, and people blocked by out-of-date files (`out_of_date`), others' locks (`locked`) or a read-only upstream (`read_only_upstream`). |
| `vertex_merges_total` (by `result`: merged, up_to_date, conflicts, locked, unrelated, behind) | Merges between branches, by hand and from merge chains. Rising `conflicts` or `locked` means chains are getting stuck. `behind` counts merges into an upstream refused because the downstream hadn't taken in the upstream's latest. |
| `vertex_locks_granted_total`, `vertex_locks_contended_total`, `vertex_locks_released_total` (by `reason`) | Locking activity and contention on shared files. |
| `vertex_sync_files_total` | Files handed out by `vx sync`. |
| `vertex_storage_duration_seconds` (by `operation`, `outcome`), `vertex_storage_cache_total` (by `result`) | S3 latency and errors (S3 holds chunk bytes; which chunks and files exist is indexed in PostgreSQL), and how often the in-memory cache answers an existence check without the database. |
| `vertex_transfer_chunks_total`, `vertex_transfer_files_total` (by `result`: new, deduplicated) | How much content clients didn't have to upload. |
| `vertex_transfer_received_bytes_total`, `vertex_transfer_sent_bytes_total` | Upload and download bandwidth. |
| `vertex_transfer_budget_wait_seconds`, `vertex_transfer_slots_used`, `vertex_transfer_slots` | Time transfers wait for a slot before touching S3, and slots in use. Slow transfers with long waits mean the instance is at its memory-based limit; slow transfers without waits mean S3 itself is slow (see `vertex_storage_duration_seconds`). |
| `vertex_cache_lookups_total`, `vertex_cache_duration_seconds` (by `category`, `result`), `vertex_cache_factory_seconds`, `vertex_cache_value_size_bytes` (by `type`) | Cache hit rate, lookup time (a hit taking milliseconds came from Redis), the cost of misses, and the size of cached values. `category="gen"` are cheap generation lookups; leave them out of hit-rate panels. |
| `vertex_grpc_errors_total` (by `method`, `status`, `exception`) | Calls that failed with an exception. `Unavailable` means overload (database pool or timeouts, S3 errors or timeouts) and is logged as a warning naming the cause; `Internal` is a server bug. Slow S3 calls (over 2 s) are also logged. |
| `vertex_gc_runs_total` (by `result`: ok, failed), `vertex_gc_duration_seconds` | Garbage collection runs and how long they take. A failed run deletes nothing and is retried at the next hourly check; the log says why. |
| `vertex_gc_chunks_deleted_total`, `vertex_gc_manifests_deleted_total`, `vertex_gc_freed_bytes_total` | Content garbage collection removed, and its size before compression (S3 frees the smaller compressed size). |
| `vertex_redis_connected`, `vertex_redis_errors_total` | Without Redis, cross-instance push falls back to 30 s checks. |
| `vertex_auth_logins_total` (by `outcome`: success, failed, disabled, throttled) | Login activity and brute-force attempts. |
| `vertex_agents_connected` | [Build agents](Build-Agents) connected to this instance. Sum across instances for the whole pool. |
| `vertex_jobs_created_total` (by `kind`), `vertex_jobs_completed_total` (by `kind`, `result`: succeeded, failed) | Jobs queued for build agents, and how they ended. |
| `vertex_jobs_queue_wait_seconds` | Time from a job being queued to an agent getting it. Climbing means too few agents, or none with the labels jobs ask for. |
| `vertex_jobs_requeued_total` | Jobs put back in the queue because their agent went away mid-job. A steady rate means agents are crashing or losing their connection. |

## Suggested alerts

These are starting points; tune the thresholds to your own baseline after a week of data.

| Alert | Condition | Usually means |
|---|---|---|
| Project write saturation | p95 of `vertex_project_lock_wait_seconds` above 1 s for 10 min | One busy project is queueing on its write lock. Check `vertex_db_commit_seconds`. |
| Slow commits | p95 of `vertex_db_commit_seconds` above 50 ms | The database's disk is slow at synchronous writes. See [Performance](Performance). |
| Overload | `vertex_grpc_errors_total{status="Unavailable"}` rising | Database pool exhausted, or S3 timing out. The server log names the cause. |
| Server bug | Any `vertex_grpc_errors_total{status="Internal"}` | A bug. Report it with the log line. |
| Stale pushes | p95 of `vertex_events_delivery_delay_seconds` above 5 s | Clients see others' locks late. Check Redis and instance CPU. |
| Redis down | `vertex_redis_connected == 0` for 5 min | Running degraded: memory-only caches and 30 s cross-instance checks. |
| Transfers starved | `vertex_transfer_budget_wait_seconds` p95 above 5 s | Instances are at their memory-based transfer limit. Add instances or memory. |
| Brute force | `vertex_auth_logins_total{outcome="throttled"}` rising | Someone is guessing passwords. Check `VX_TRUSTED_PROXIES` if it's everyone. |
| Garbage collection failing | `increase(vertex_gc_runs_total{result="failed"}[1d]) > 0` | A run couldn't read a manifest or reach S3, so nothing was deleted. The log names the cause. |
| Build agents missing | `sum(vertex_agents_connected) == 0` for 10 min, where agents are expected | Agents can't reach the server: check their logs (they name the cause). |
| Stuck merge chains | `vertex_merges_total{result=~"conflicts\|locked"}` rising | Automatic merges are being refused. Resolve them with `vx merge`. |

## Beyond Vertex's own metrics

These come from the server itself. To tell whether a slow server is waiting on its disks or its database, also
scrape the hosts and the database:

- [node_exporter](https://github.com/prometheus/node_exporter) on every host running Vertex, PostgreSQL or the S3
  store: disk latency (`node_disk_write_time_seconds_total` / `node_disk_writes_completed_total`), CPU per mode
  including iowait, and on ZFS the `node_zfs_*` pool and ARC statistics.
- [postgres_exporter](https://github.com/prometheus-community/postgres_exporter), with `pg_stat_statements` loaded
  (`shared_preload_libraries`): commits, locks, wait events, WAL and checkpoint timing, and time per statement.
- [cAdvisor](https://github.com/google/cadvisor) when several services share one machine, to see which one uses the
  CPU.
- A 5 s scrape interval while benchmarking, so short spikes and ramps are visible.

## Logs

The server logs with Serilog to the console (`docker logs`). Overload (`Unavailable`) is logged as a warning that
names its cause, and S3 calls slower than 2 s are logged too, so a stall shows in the log as well as in metrics.

## Adding a metric (contributors)

Add counters and histograms to `Vertex.Server/Telemetry/VertexMetrics.cs`, and add a row to the table above. Never
write per-request rows to PostgreSQL for monitoring.
