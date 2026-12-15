# Benchmarking a deployment

`Vertex.Tests` builds `vx-bench`, which loads a server the way real clients do (same gRPC-Web calls as `vx`, through
the same client interfaces) and reports client-side latency percentiles and throughput, with each scenario's UTC
window so you can line it up with the server's [metrics](../server/monitoring.md). It uses your `vx login` for the
server (or `--token`, or `VX_BENCH_TOKEN`) and creates a `bench-<time>` project per run (or uses `--project`).

```sh
vx login https://vertex.example.com
dotnet run -c Release --project Vertex.Tests -- all --server https://vertex.example.com --profile standard
dotnet run -c Release --project Vertex.Tests -- soak --server https://vertex.example.com --duration 30m
dotnet run -c Release --project Vertex.Tests -- soak --server https://vertex.example.com --profile team --duration 10m
```

## Scenarios

| Scenario | What it measures |
|---|---|
| `latency` | The floor under every other number: round trips for cheap REST and gRPC-Web calls, the cost of a fresh connection (as each `vx` command pays), and cheap calls per second. |
| `upload` | Pushing new large assets at each stream count. Nothing deduplicates, so every byte goes to S3; half the assets are incompressible. |
| `dedup` | What a re-submit costs: unchanged assets should send nothing, and an asset with 5% rewritten only the chunks around the edit. |
| `download` | Pulling the uploaded assets into an empty folder at each stream count, verifying every byte, then pulling edited versions over the old files to measure local chunk reuse. |
| `submit` | The first submit of a whole project (tens of thousands of files) as one revision, then a full sync, an incremental edit and sync. |
| `submitters` | Many developers submitting small revisions to one branch at once, where the project's write lock shows up. |
| `locks` | Lock and release traffic from many workspaces, half on their own files and half fighting over a shared set. |
| `events` | How fast a change reaches everyone watching: many event stream subscribers while one workspace locks and releases a file ten times a second. |
| `soak` | A studio's steady state, for watching dashboards: all of the above at once until `--duration` or Ctrl+C, with a line every 10 s. |

`all` runs every scenario except `soak`, in order. Each simulated client gets its own connection, like separate
machines.

## Profiles

| Profile | Size | Pacing |
|---|---|---|
| `smoke` | About 2 minutes | Flat out |
| `standard` | 2 GB of assets, 100,000 files, 16 clients | Flat out |
| `stress` | 10 GB, 250,000 files, 64 clients | Flat out |
| `team` | 100 clients across 10 projects | Like people: a submit every 30-60 s, a lock every 10-30 s, everyone with an event stream open |

`smoke`, `standard` and `stress` run flat out: every simulated developer submits or locks again the moment the last
call returns, so they measure the server's **ceiling**. `team` paces clients like people, so its numbers are **what
users feel**.

Flags override single values: `--clients`, `--concurrency`, `--duration`, the size flags, `--think 30-60` and
`--lock-think 10-30` (seconds, `0` for none) for pacing, and `--num-projects N` to spread load over `<project>-01..N`,
like several teams on one server instead of everyone queueing on one project's write lock.

## Reading the results

Reports are printed as tables and saved as Markdown and JSON in `./bench-results`. A scenario fails only for wrong
answers (missing events, refused valid submits, corrupt downloads). Slow results are reported, not failed. Errors are
classified (`http 429`, `grpc Unavailable`, ...) so overload shows up as such.

Run it from a machine outside the server's network to include the proxy, or against the origin directly to leave it
out. Scrape Prometheus every 5 s while it runs, and compare the scenario windows with
`vertex_project_lock_wait_seconds`, `vertex_db_commit_seconds` and `vertex_transfer_budget_wait_seconds` to see which
resource ran out first.

## For contributors

Changes on a hot path should come with numbers: run at least
`dotnet run -c Release --project Vertex.Tests -- all --profile smoke` against the local compose stack before and after.
See `Vertex.Tests/AGENTS.md` for how scenarios are written.
