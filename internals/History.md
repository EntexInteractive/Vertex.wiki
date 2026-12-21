All history lives on the server, in PostgreSQL. This page covers how revisions are stored, how a submit decides
whether it's allowed, and why writes to a project are serialized.

## Tables

| Table | Holds |
|---|---|
| `projects.counters` | Per project: `revision_counter` (the last `#N`) and `event_seq` (the last event number). Every write to the project locks this row. |
| `revisions.revisions` | One row per revision: number (unique per project), branch, author, message, time. |
| `revisions.changes` | Each revision's file changes: path, action (created, modified, deleted) and new file id (none for a deletion). A move is a deletion plus a creation. |
| `revisions.head` | Each branch's latest file list: path → file id, plus the revision that last changed each file. Kept up to date by every submit and merge, so sync and submit never replay history. |
| `revisions.merges` | Every merge between two branches: the source revision it took and the target revision it wrote (if any), for finding the next merge base. Merges with an upstream also record `upstream_revision` and `downstream_revision`, the revisions they left in step. |
| `branches.branches` | Branches, their parent, `base_revision` (the parent's head when the branch was copied) and `merge_to`. |
| `branches.upstreams` | A branch's upstream in another project, the paths the upstream owns (`NULL` for its top-level folders and files) and whether they are read-only on the branch. |
| `locks.locks` | Current locks: branch, path, holder, workspace, host (the machine), time. |

Timestamps are `BIGINT` Unix milliseconds. Revisions are never edited. They are only removed together with their
branch (`vx branch -d`), which is why a branch others were created from or merge into can't be deleted.

Paths are compared ignoring case: `revisions.head` and `locks.locks` key on `path_key`, the lowercased path, because
game projects live on case-insensitive file systems, so `Hero.uasset` and `hero.uasset` are one file.

## Revision numbers

Revisions are numbered per project, across all its branches, from `projects.counters.revision_counter`. Numbers are
gapless and increase in commit order, so `#42` names one revision in the project, and "everything after #40 on this
branch" is a simple range.

## Submitting

`RevisionService.Submit` first does everything that doesn't need the project's write lock:

- Validates the request: a message, at least one change, at most 250,000 files, valid paths, no path twice.
- Checks write access.
- Checks that every file id is in the content index, so a revision can never point at content that wasn't uploaded.

Then `RevisionsRepository.SubmitAsync` runs one transaction:

1. Lock the project's counters row and take the next revision number.
2. **Out-of-date check**: each change carries its base file id (what the workspace last synced). If the branch's head
   has a different id for that path, someone submitted it since, and the submit is refused with
   "Changed on the server since your last sync: … Run 'vx sync', then submit again."
3. **Lock check**: if anyone else's workspace holds a lock on a changed path on this branch, the submit is refused,
   naming the holder and machine.
4. Write the revision, its changes, and the new head rows. Changes that match the head already are dropped; if nothing
   is left, no revision is written ("Nothing to submit").
5. Release the submitter's locks on the submitted paths.
6. Append `revision.created` (and `lock.released`) events.
7. Commit.

After the commit the server caches the branch's new head revision, notifies event subscribers, and runs the branch's
[merge chain](Branching-and-Merging#merge-chains).

A submit is atomic: either every file lands in one revision or none do.

## Why one write at a time per project

Steps 2 and 3 are only correct if no other write to the project can slip in between the check and the commit. Rather
than lock individual paths, every write transaction for a project (submit, merge, lock, unlock) starts by locking the
project's single counters row. That gives:

- **Gapless, ordered revision numbers** without a sequence that can skip.
- **Exact checks**: a lock can't be granted between a submit's lock check and its commit, and two submits of the same
  file can't both pass the out-of-date check.
- **Gapless event numbers**, which clients rely on to resume streams.

The cost is that a project does at most one write per commit latency. Vertex keeps that cheap:

- Uploads, access checks and content checks happen before the transaction.
- Statements inside the transaction are batched with `NpgsqlBatch` into as few round trips as possible, and nothing
  calls S3 or other services while the row is held.
- Lock and unlock requests that arrive together are combined into one transaction by `ProjectWriteQueue`.
- Merges plan without the lock and only take it to write, replanning if the branches moved.

`vertex_project_lock_wait_seconds`, `vertex_project_lock_held_seconds` and `vertex_db_commit_seconds` show where the
time goes. See [Performance](Performance#writes-serialize-per-project).

## Reading the head

`GetHeadChanges` serves `vx sync`, `vx clone` and `vx switch`:

- **Fast path**: syncing to the latest from a revision at or after the branch's base reads `revisions.head` for paths
  changed since the workspace's revision. This is every normal sync.
- **Slow path**: an older target revision, or a workspace synced before the branch was copied from its parent,
  rebuilds the full file list from `revisions.changes` along the branch's parent chain
  (`RevisionsRepository.GetFilesAtRevisionAsync`) and marks the answer `full`, so the client removes files that aren't
  in it.

Results are paged (10,000 files per page) with a page token that pins the target revision, so a submit that lands
between pages can't mix two versions into one sync.

## Branches

Creating a branch copies the parent's `revisions.head` rows in one transaction under the counters lock and records
the parent's head as `base_revision`. No content is copied. A branch's head revision is
`GREATEST(base_revision, its own latest)`. A blank branch starts with no rows and no base. See
[Branching and merging](Branching-and-Merging).

## Finding what a merge changes

A merge, and the merge preview behind each arrow of the desktop app's branch graph, first finds the paths whose file
ids differ between the two heads, then looks up each one's id at the merge base. The cost follows what changed, not how
many files the branches have:

- **Within a project**, only paths changed since the two shared their files can differ. A branch's head rows are only
  written by its own revisions (every write and delete is in `revisions.changes`) and by the copy of its parent at its
  base revision. So the candidates are the own changes of each branch on the two parent chains below their nearest
  common ancestor, plus the ancestor's changes between the two copy points, and only those paths are compared. On
  production's 350k-file branches that takes 70-200 ms where comparing the whole file lists took 2-5 s.
- **With an upstream** (another project) there's no shared history to narrow it down, so both whole file lists are
  compared. A merge into the upstream only compares the paths it owns: the link's paths, or the upstream's top-level
  folders and files, which are cached under the upstream's head.
- **Previews** are cached under both heads and the last merge, so the graph only compares files again after a branch
  moves. A preview the graph gives up on after 15 s goes on in the background and caches its answer for the next view.

## Upstreams

A branch can take its files from a branch of another project (`branches.upstreams`). The two are merged with the
ordinary merge (`MergesRepository`), with differences that come from the two projects numbering their revisions
separately:

- The upstream is **not** the branch's parent. Parent chains compare revision numbers along the chain
  (`LEAST(upto, base_revision)`), which only works within one project. Taking the upstream's files in is a normal
  revision on the downstream branch instead.
- **The merge base** is the upstream's own state, read from the upstream's history: the highest `upstream_revision`
  of the merges between the two. Before the first merge there is no base, so the first merge copies every upstream
  file the branch doesn't have and flags files both have with different content.
- **A merge into the upstream** sends only the paths it owns, and only from a downstream that has taken in the
  upstream's head (`upstream_revision` = upstream head). Then the base is the upstream's head, and every difference
  left in its paths is the downstream's own change. Otherwise it is refused as `Behind`.
- **Every merge between the two records where they stand**, even one that changes no files, so "behind" counts are
  exact: pulling records the upstream head it took and the downstream revision it left; pushing records the upstream
  revision it wrote and the downstream revision it came from.
- **Inheritance**: creating a branch from one with an upstream copies the link and records, as the new branch's own
  agreement, the parent's latest `upstream_revision` whose `downstream_revision` is at or before the copied revision.
  A merge within a project does the same for the target (`CarryUpstreamsSql`), so merging an engine update from a
  staging branch into main leaves main up to date with the engine as well.
- **Read-only** links are checked by submit in the same round trip as the head and locks, against a fixed path list
  stored when read-only was set.
- A merge locks only the **target's** project counters row. The other project's head is read in the same snapshot,
  and the usual re-read under the lock replans if it moved.

## Code

- `Vertex.Server/History/RevisionService.cs`, `RevisionsRepository.cs`
- `Vertex.Server/History/MergesRepository.cs`, `AutoMerger.cs`
- `Vertex.Server/History/LockService.cs`, `LocksRepository.cs`, `ProjectWriteQueue.cs`
- `Vertex.Server/Branches/BranchesRepository.cs`, `UpstreamsRepository.cs`, `UpstreamLinks.cs`
- `Vertex.Server/Database/schema.sql`
