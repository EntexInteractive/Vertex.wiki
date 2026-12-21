Every change that other parts of Vertex may react to (locks, revisions, merges, build agents' jobs) is recorded as a
**project event**. Clients get events pushed over a stream, and server-side features react to them through event
handlers. There is one mechanism for all of this. Vertex has no per-feature polling and no other journals.
Changes that belong to no project, such as build agents connecting, are [server events](#server-events).

## Event types

| Type | When |
|---|---|
| `lock.locked` | Paths were locked on a branch. |
| `lock.released` | Locks were released, with a reason: `submitted`, `reverted` or `unlocked`. |
| `revision.created` | A revision was submitted to a branch. |
| `merge.completed` | Another branch was merged into this one (by hand or by a merge chain). |
| `merge.refused` | A merge into this branch was refused because files changed on both. Automatic merges are flagged, since a refused one means the chain is stuck. |
| `job.created` | A job was queued for a [build agent](Build-Agents). This wakes every server instance's job dispatcher. |
| `job.assigned` | A build agent was given a job. The event's host is the agent's name. |
| `job.requeued` | A job went back in the queue because its agent went away first, with the reason. |
| `job.completed` | A build agent finished a job: `succeeded` or `failed`, with its message. |

Names are `area.what`. Each event has a JSON payload. One operation is one event: locking 10,000 files is one event
listing them.

## The journal

Events are rows in `events.events`, numbered per project with **gapless** sequence numbers from
`projects.counters.event_seq`. A writer appends its event in the **same transaction** as the change it describes
(`EventStore.AppendAsync`, or `CreateAppendCommand` inside a batch), so an event exists exactly when the change
committed. Because the counters row is locked for the transaction, events commit in sequence order: a reader that has
seen event N and asks for "after N" can never skip one.

After the commit, the writer calls `INotificationService.NotifyAsync` to wake readers. The journal is the truth;
the notification is only a wake-up. A lost wake-up delays an event, but never loses it.

`EventPruner` deletes events older than 7 days, once an hour.

## Pushing to clients

```text
 submit/lock tx ──commit──▶ NotifyAsync ──Redis PUBLISH events:<project>──▶ every instance
                                                                            │
                                         NotificationService (one pattern subscription per instance)
                                                                            │
                                         ProjectFeed (one per project with live subscribers)
                                           reads new events from the journal once
                                                                            │
                                         fan-out to every local EventFeed.Subscribe stream
```

- Each server instance holds one Redis pattern subscription (`events:*`), not one per client.
- Each project with live subscribers on that instance has one `ProjectFeed`. On a wake-up it reads the new events from
  the journal **once** and fans them out to every local stream, so 200 connected artists cost one query, not 200.
- Without Redis, an instance wakes its own feeds directly, and checks every 30 s for events written by other
  instances.
- `EventFeedService` serves `EventFeed.Subscribe` (`Events.proto`). A client subscribes with the last sequence number
  it saw and gets everything after it, then live events. Streams send a heartbeat every 30 s, so dead connections are
  noticed, and end after 30 minutes, so connections rebalance across instances; clients reconnect and resume.

On the client, `WorkspaceMonitor` keeps a stream open for the interactive session, stores the last sequence number in
`.vx/index`, and reconnects with back-off. One-off commands use `GetLockEvents` instead. Its no-change path is
answered from Redis (the latest sequence number is cached under `events:seq:{project}`) without touching PostgreSQL.

## Server events

Some live state belongs to the whole server rather than a project: today, [build agents](Build-Agents). Changes to
it are **server events**, sent to every server instance and on to server admins who follow them. They describe what
is true now rather than history, so they aren't recorded and have no seq. A client loads the state first (the stream
starts with `Resync`), then applies events as they come, and after reconnecting it gets `Resync` again and reloads.

| Type | When |
|---|---|
| `agent.added`, `agent.updated`, `agent.removed` | An admin added an agent, changed it (labels, turned off or on, new token) or removed it. |
| `agent.connected` | An agent connected and is waiting for jobs (or still working on one after reconnecting). |
| `agent.disconnected` | An agent disconnected, or stopped responding (its server instance went away). |
| `agent.busy`, `agent.idle` | An agent took a job, or finished it. |

Each carries the agent's name and status afterwards (`online`, `busy`, `offline`, `disabled`). Clients follow them
with `EventFeed.SubscribeServer` (server admins only); the Agents page in the desktop app and the browser follows
`/api/agents/events` and reloads its list on each. Between instances they travel on one Redis channel
(`server:events`).

## Server-side handlers

Server features that react to events implement `IEventHandler` and are registered in DI. `EventDispatcher` runs them:

- Each handler has a durable per-project cursor in `events.cursors`, under the handler's name.
- Delivery is **at least once** and in order. A handler that throws leaves the event unhandled, and it's retried
  later, so handling must be repeatable.
- With several server instances, each project's cursor is claimed with `FOR UPDATE SKIP LOCKED`, so one instance at a
  time runs a handler for a project.
- `vertex_events_handler_lag` shows how far behind each handler is.

`MergeChainRetryHandler` (`merge-chain-retry`) is the first real one: on `lock.released` it re-runs the merge-chain
hops that were stopped by locks on that branch (recorded in `branches.blocked_merges`). `LoggingEventHandler`
(Development only) logs every event. Build triggers, notifications and plugins will be handlers too.

## Adding an event (contributors)

1. Add a type constant in `Vertex.Server/Events/ProjectEvent.cs` (`EventTypes`) and a payload record.
2. Append it in the same transaction as the change, then call `NotifyAsync` after commit (see
   `ProjectCalls.AfterCommitAsync`).
3. If clients need it, add it to `Events.proto` and build the whole solution.

## Metrics

`vertex_events_recorded_total` and `vertex_events_delivered_total` (by `type`), `vertex_events_delivery_delay_seconds`,
`vertex_event_streams`, `vertex_event_feeds` and `vertex_events_handler_lag`. See
[Monitoring](Monitoring).

## Code

- `Vertex.Server/Events/EventStore.cs`, `ProjectEvent.cs`, `NotificationService.cs`, `EventFeedService.cs`,
  `EventDispatcher.cs`, `EventPruner.cs`
- `Vertex.Server/Protos/Events.proto`
- `Vertex.Core/Net/Interfaces/EventsInterface.cs`, `Vertex.Workspaces/WorkspaceMonitor.cs`
