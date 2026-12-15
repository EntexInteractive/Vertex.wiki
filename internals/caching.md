# Caching

Most calls a busy server answers are reads of things that rarely change: who owns this token, does this branch exist,
what access does this user have. Vertex caches those in two layers, so the common path never touches PostgreSQL, and
keeps the cache correct by invalidating on every write rather than waiting for entries to expire.

## Layers

```text
 read ──▶ in-process memory ──miss──▶ Redis ──miss──▶ PostgreSQL
                ▲                       ▲                  │
                └───────── fill ────────┴──────────────────┘
```

- **Memory** is per instance and answers in microseconds.
- **Redis** is shared by all instances and answers in about a millisecond. It's optional: without it, the server runs
  with memory only.
- **PostgreSQL** is the truth.

Simple reads go through `DapperContext` with a key from `CacheKeys`. `vertex_cache_lookups_total` and
`vertex_cache_duration_seconds` (by `category` and `result`) show hit rates and where hits came from; a hit taking
milliseconds came from Redis.

## Staying correct

- **Every write invalidates the keys it makes stale**: `ExecuteAsync(..., invalidate)` for single statements, or
  `InvalidateAsync` after a transaction commits. Invalidation reaches every instance's memory layer through Redis.
- **Missing rows are cached too**, so a lookup for a branch that doesn't exist is cheap. Creating a row must therefore
  invalidate its lookup keys.
- **Generation keys** cover values many writes affect, such as lists and access levels. The cached value's key
  includes a generation number (`GenerationAsync`), and a write bumps the generation (`BumpAsync`) instead of finding
  every affected key. Old entries simply stop being read. Generation lookups are cheap and are reported as
  `category="gen"`; leave them out of hit-rate panels.
- **Monotonic counters** (the latest event sequence number, a branch's head revision) are stored with `SetMaxAsync`,
  which only ever raises the value. A slow reader can't write an older value back over a newer one.
- **Keys are case-sensitive.** Only names the database compares ignoring case are lowercased in keys.

## What's never cached

- Reads that make a security decision: credentials, password hashes, the count of active admins.
- Reads inside a transaction that needs a consistent snapshot, such as a submit's head and lock checks.
- Anything per request that's written as often as it's read.

Cache a read when it's read far more often than written and every write can invalidate it.

## Other uses of Redis

Besides the cache, Redis carries:

- **Event wake-ups** between instances (`events:{project}` channels). See [Events](events.md).
- **Login throttling counters**, so failed-login limits hold across instances. See
  [Users and permissions](../permissions.md#brute-force-protection).

Everything in Redis can be rebuilt, which is why it should run as a pure cache with no persistence. See
[Configuration](../server/configuration.md#redis).

## Content existence

The content index (which chunks and files are stored) has its own in-memory cache of positive answers, each kept for
at most 10 minutes. Content only disappears through garbage collection, which first condemns it, waits out a grace
period of at least 15 minutes and then a further 5-minute window, so a cached "yes" is never relied on after the
content is gone. The expiry is absolute, not sliding, so a hot entry can't outlive those waits. Negative answers
aren't cached, because the chunk may be uploaded a moment later. `vertex_storage_cache_total` shows its hit rate. See [Storage](storage.md).

## Serialization

Cached values are serialized with Newtonsoft.Json (`NewtonsoftCacheSerializerFactory`), the same as the REST API, so
a model that round-trips over REST round-trips through the cache. `vertex_cache_value_size_bytes` shows value sizes.

## Code

- `Vertex.Server/Database/CacheContext.cs`, `DapperContext.cs`, `CacheKeys.cs`, `RedisSubscriber.cs`,
  `NewtonsoftCacheSerializer.cs`
- `Vertex.Server/Files/FilesRepository.cs` (content existence cache)
