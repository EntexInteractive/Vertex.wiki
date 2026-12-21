A workspace is any folder with a `.vx/` directory at its root. It holds your files and just enough metadata to know
what changed, never history. This page covers what's in `.vx/`, how `vx status` stays fast on 100,000+ files, and how
sync, switch and the per-user files work.

## What's in `.vx/`

| File | Contents |
|---|---|
| `config` | The server address, project, branch, workspace id and user (`WorkspaceConfig`). |
| `index` | A SQLite database (`WorkspaceIndex`). |

The index has three tables:

- **files**: one row per known file: path, size, last write time, when it was indexed, its current file id, and its
  **base id** (the file id as last submitted or synced). Comparing the current id with the base id is what makes a
  file "modified"; a row with no base id is a new file.
- **meta**: the synced revision and the last lock event sequence number seen.
- **locks**: a mirror of the branch's locks, and which ones are this workspace's own.

The schema is versioned with SQLite's `PRAGMA user_version` and upgraded in place when a newer `vx` opens an older
workspace. An older `vx` refuses a newer index and asks you to update.

Commands find the workspace by walking up from the current folder, the way git finds `.git/`. Running a command
outside any workspace gives an error naming `vx init` or `vx clone`.

## Scanning: the stat cache

`vx status`, `submit`, `sync` and `revert` all start with a scan (`WorkspaceScanner`). Hashing every file every time
would take minutes on a large project, so the scanner trusts each file's **size and last write time**:

1. List the whole tree once (one directory enumeration, not one call per file), skipping `.vx/` and ignored folders.
2. For each file, look up its index row. If the size and timestamp match the index, reuse the stored file id without
   reading the file.
3. Otherwise read, chunk and hash it, and update the row.
4. Tracked rows with no file on disk are deletions. A deletion and a creation with the same content id are reported as
   a **move**.

This is what keeps `vx status` under half a second for 100,000 unchanged files. `vx status --force` re-hashes
everything if you ever suspect the cache.

### The racy-write window

A file can be modified twice within the timestamp's resolution, and the second write would then look unchanged. The
scanner guards against this the way git does: a file's stats are trusted only if its last write time is more than
2 seconds older than when it was indexed. A file written just before or during a scan is hashed again next time.

### Ignore rules

`.vxignore` (or the root `.gitignore` when there is no `.vxignore`, plus an implicit `.git`) is applied only to
untracked files, so ignoring a tracked file never deletes it from the server. Ignored
folders are skipped during the listing, so `DerivedDataCache/` costs nothing to scan. See
[Ignore rules](Ignore-Rules).

### Paths and case

Paths in the repository use `/` separators. On Windows and macOS, paths are compared ignoring case, and a file whose
name differs only in case keeps the index's spelling, so it doesn't appear as a new file.

## Syncing

`vx sync` and `vx switch` share one routine (`WorkspaceSync`):

1. Scan, so local changes are known and protected.
2. Ask the server for the head changes since the synced revision (`GetHeadChanges`), paged 10,000 files at a time. A
   normal sync gets only what changed. A first sync, an older revision, or a new branch gets the **full** list.
3. Download files whose content id differs from the index, reusing chunks from the local copy (see
   [Storage](Storage#downloading)).
4. If the list was full, remove tracked files that aren't in it.
5. Record the new synced revision.

Files changed locally are never overwritten. They're reported as conflicts with the command that resolves them.
`vx sync --clean` discards local changes between steps 1 and 2 instead: new files are deleted, everything else is
restored the way `vx revert` does it, and a second scan confirms a clean workspace, so the sync overwrites nothing
and the discarded files' locks are released.

`vx fetch` skips all of this. It doesn't scan or download: it asks for the revisions after the synced revision
(`GetRevisions`) and runs only the lock step's event catch-up, so it's cheap enough to run any time.

`vx switch` first refuses if anything is changed, then drops the old branch's lock mirror and the read-only flags it
set (`WorkspaceLocks.ForgetBranch`), switches `.vx/config` to the new branch with the synced revision reset to 0, and
then syncs. If it's interrupted, the workspace is already on the new branch and `vx sync` finishes the job.

## Unlinking

When a workspace's project is deleted (by deleting its default branch from inside the workspace), `vx` removes the
`.vx/` folder (`VWorkspace.Unlink`, clearing read-only flags first) and leaves every other file in place, so the
folder is an ordinary folder again and `vx init` can start a new project in it.

## Locks in the workspace

After every scan, the lock step (`WorkspaceLocks`) locks changed files, releases unchanged ones, applies others' lock
events since the stored sequence number, and flips read-only flags only where a lock changed. The interactive session
runs the same logic live from a file watcher and the event stream (`WorkspaceMonitor`), and pauses itself while a
command runs, so the index has one writer at a time. See [File locking](Locking).

## Per-user files

Outside workspaces, `vx` keeps two files in `~/.vertex/` (`VX_CONFIG_DIR` moves the folder):

| File | Contents |
|---|---|
| `credentials` | One login token per server, from `vx login`. Encrypted with DPAPI on Windows; mode 600 elsewhere. |
| `config.json` | Settings from `vx config`, today only the default server. |

The server for a command is chosen in this order: `--server`, the workspace's server, `vx config server`, then
`http://127.0.0.1:5000`. `vx init`, `vx clone`, `vx fetch` and the desktop app write the server they used into the
workspace's `.vx/config` (`Address=`), so changing the default server later never points an existing workspace at a
server that doesn't have its project. Workspaces created before this have no `Address=` line and follow the default
server; add the line by hand to pin one.

## Code

- `Vertex.Workspaces/VWorkspace.cs`, `WorkspaceConfig.cs`, `WorkspaceIndex.cs`
- `Vertex.Workspaces/WorkspaceScanner.cs`, `WorkspaceLocks.cs`, `WorkspaceMonitor.cs`
- `Vertex.Cli/Files/WorkspaceSync.cs`
- `Vertex.Workspaces/IO/IgnoreRules.cs`, `Vertex.Workspaces/Auth/CredentialStore.cs`,
  `Vertex.Workspaces/Config/UserConfig.cs`
