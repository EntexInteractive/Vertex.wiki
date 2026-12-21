Branches in Vertex are cheap server-side copies, and merges run entirely on the server, at the file level. Nothing is
downloaded to branch or merge. You sync afterwards to get the result.

## Branches

```sh
vx branch                 # the current branch, and where it merges to
vx branch list            # every branch of the project
vx branch feature-x       # a new branch with the current branch's files as last submitted
vx switch feature-x       # switch this workspace to it
vx branch -d feature-x    # delete it (asks first)
```

A new branch copies its parent's files **as last submitted**, not your workspace. Unsubmitted changes stay behind in
the workspace, and `vx branch` warns about them. Submit first if you want them on the new branch.
`vx branch experiment --blank` starts a branch with no files and no shared history (so it can't be merged with the
others).

The project's default branch (the one `vx init` made, usually `main`) is special: it can only be deleted as the
project's last branch, and deleting it deletes the project. See
[Deleting the default branch](Commands#deleting-the-default-branch-and-the-project).

`vx switch` refuses while you have local changes, then downloads only the files whose content differs between the
two branches. Switching between two branches of a 100 GB project that differ in a handful of files takes seconds.

### How branching works inside

Creating a branch copies the parent's rows in `revisions.head` (path → content id) in one transaction. That's metadata
only: no content is copied, because chunks are shared by content id. The new branch records the parent's head
revision as its `base_revision`. A branch's head revision is the greater of its base and its own latest revision.

Syncing to the latest revision reads `revisions.head` directly (the fast path). Syncing to an older revision, or a
workspace last synced before the branch was copied, rebuilds the file list from history along the branch's parent
chain and tells the client the list is complete, so it also removes files that aren't in it. See
[History and revisions](History).

## Merging

```sh
vx merge feature-x                          # bring feature-x into the current branch
vx merge feature-x --into main              # or into another branch
vx merge feature-x --take-source            # files changed on both: feature-x wins
vx merge feature-x --keep-target            # files changed on both: the current branch wins
vx sync                                     # get the result
```

A merge takes every file changed on the source since the last merge between the two branches and writes them as one
revision on the target. It works between any branches that share history: a parent and child in either direction, or
siblings cut from the same branch.

### What counts as a conflict

Vertex merges **whole files, never their content**. Binary assets can't be merged line by line, and for text files a
server-side line merge would hide surprises. For every path whose content differs between the two branches, the
server compares three content ids: the file at the **merge base** (B), on the **source** (S) and on the **target** (T).

| Situation | Result |
|---|---|
| Only the source changed it (T = B) | The target takes the source's version. |
| Only the target changed it (S = B) | Nothing to do. |
| Both changed it | Conflict. |

Any conflict refuses the whole merge and lists the files, unless `--take-source` or `--keep-target` picks a side for
all of them. A file locked on the target by someone else also blocks a merge that would change it, so a merge never
overwrites work in progress.

To merge some conflicting files one way and some the other, resolve them by hand on the target branch: sync both
versions, keep the one you want, submit on the target, and merge again.

### The merge base

The base is the newest state both branches contain:

- What a branch contains is followed through its parent chain and every merge into it, recorded in
  `revisions.merges`, including merges that came by way of other branches. If main was merged into release-1.0 and
  release-1.0 into release-2.0, release-2.0 already contains main as of that merge, even though main was never merged
  into it directly.
- Of the branches both contain, the base is the one with the newest revision both contain, as of that revision:
  usually the source or the target as of the latest merge between them, else the nearest branch both were cut from
  (the parent for a parent and child, the branch both were cut from for siblings).

Every merge is complete: conflicts either refuse it or are settled by `--take-source`/`--keep-target`. Every merge
that settles anything is recorded, even when it writes no revision, so a conflict you settled once never comes back.

### Concurrency

Planning a merge can read a lot of history, so it runs without blocking the project's other writes. The write then
takes the project's write lock, checks in the same round trip that neither branch moved and no merge between them was
recorded since the plan was made, and plans again if one was. A merge can't silently overwrite a submit that landed
while it was planning.

## Merge chains

A branch can name a **merge target**. Every revision that lands on it, by submit or by merge, is then merged on into
that branch by the server, hop by hop:

```sh
vx branch release-1.0 --merge-to release-2.0
vx branch release-2.0 --merge-to main
# a fix submitted to release-1.0 now lands on release-2.0 and main too
```

`vx submit` prints each hop. Rules:

- Each hop is an ordinary merge with no conflict resolution, so a chain never overwrites anything. It stops at the
  first hop that conflicts, hits a lock, or has nothing to do, and it continues past a target only when that hop wrote
  a revision.
- The revision that started the chain stands either way.
- A hop stopped by locked files carries on by itself: as soon as the locks on the target are released (unlocked,
  reverted or submitted), the server runs the chain again from that hop, credited to the person whose revision
  started it. `vx submit` says so ("It merges by itself once the lock is released").
- A hop stopped by a conflict waits for a person: settle it with `vx merge <branch> --into <target>` and a side, and
  the chain carries on from there. Otherwise the next revision on the branch tries again, because a merge takes
  everything since the last merge between the two.
- Targets must share history with the branch, and loops are refused. A branch that others merge into can't be deleted.
- `vx branch --merge-to none` stops the chain. `vx submit --merge-to <branch>` does a one-off merge after a submit.

Refused automatic merges are recorded as `merge.refused` project events (completed ones as `merge.completed`), so
server-side handlers can react to a stuck chain. Clients don't show these events yet; watch `vx submit`'s output.

This is the job Robomerge does for Perforce studios, built into the server.

## Sharing an engine across projects

A game built on a custom engine, or several games on one studio engine, keeps the engine in its own project and
links each game to it as an **upstream**:

    UE5/main  ──merge──>  UE5/release  ──upstream──>  Redzone/main
                                       └─upstream──>  Blackout/main

    vx init --upstream UE5/release      # a new game, starting with the engine's files
    vx upstream set UE5/release         # or link an existing branch, then:
    vx merge upstream                   # take in the engine's new revisions
    vx merge --into upstream            # send the game's engine fixes back
    vx upstream                         # where the game stands: "UE5/release #500, 12 behind"

- **Each game holds its own copy of the engine's files**, side by side with its own in one root (`Engine/` next to
  `RedzoneGame/`), so a sync or clone gives you everything. Only the file list is copied; the content is stored once
  for all projects.
- **Games take engine updates when they choose.** `vx merge upstream` takes everything the engine got since the
  game's last merge with it, as one revision. Files changed on both sides are listed, as in any merge. Many studios
  take engine updates on a staging branch first (`vx branch engine-staging`, which inherits the upstream), test there,
  then `vx merge engine-staging --into main`. Main then counts as up to date with the engine too.
- **Game teams can fix the engine.** Engine files are writable in the game by default. `vx merge --into upstream`
  sends the game's changes to them back, and only them: the game's own files never go up. It needs the game to have
  taken in the engine's latest first, so every difference left is the game's own change. If engine changes should
  only ever happen in the engine project, make the link read-only: `vx upstream set UE5/release --read-only`.
- **You always know which engine you're on.** `vx upstream` shows the engine revision the branch has taken in and how
  many came after it. `vx upstream --json` gives build scripts the same, and `vx sync` says when the engine has new
  revisions.
- The upstream's revision numbers are its own project's: `UE5/release #500` and `Redzone #500` are unrelated.
- Pulling needs read access to the engine project, sending changes up needs write access to it, and linking needs
  manage access to the game. An engine branch can't be deleted while games take files from it.

This is what Perforce stream imports (`import` for read-only, `import+` for writable) and components do, without
mapping the engine into each game's view: each game has a real copy it can branch, and a branch made from it inherits
where it stands with the engine.

## See also

- [Best practices](Best-Practices#branches) for branch strategies.
- [`vx branch`](Commands#branch), [`vx switch`](Commands#switch), [`vx merge`](Commands#merge).
