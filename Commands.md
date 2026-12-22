Access
======

    vx access [--project] [--server] [--verbose]

Shows who can access the project: every user and group with a grant and their level (`read`, `write` or `manage`).
Only they and server admins can see the project. Run it inside a workspace to see that workspace's project, or name
one with `--project`.
See [Users and permissions](Permissions).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| project | \-p | string | No | The project. Defaults to the current workspace's project. |
| server | \-s | string | No | The server address to use. Defaults to the workspace's server, then the one set with `vx config server`, then `http://127.0.0.1:5000`. |
| verbose | \-v | bool | No | Displays verbose output. |

Access grant
------------

    vx access grant <name> <level> [--project] [--server] [--verbose]

Gives a user or group `read`, `write` or `manage` access to the project. Users and groups share one namespace, so you
don't say which one `name` is. Granting again changes the level. A user's effective level is the highest of their own
grant and their groups' grants.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| level | | string | Yes | `read` (sync and view history), `write` (submit and lock) or `manage` (manage access and branches). |
| name | | string | Yes | A user or group. |
| project | \-p | string | No | The project. Defaults to the current workspace's project. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Requires manage access to the project. Server admin isn't a project level: use `vx user admin` for that._

#### Examples

Let everyone in the `artists` group submit and lock:

    vx access grant artists write

Let one contractor read a different project without being in its workspace:

    vx access grant contractor-jo read -p game

Let the leads manage access and branches:

    vx access grant leads manage

Access revoke
-------------

    vx access revoke <name> [--project] [--server] [--verbose]

Removes a user's or group's grant. Members of a group keep any access they have through their own grant or other
groups.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | A user or group. |
| project | \-p | string | No | The project. Defaults to the current workspace's project. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Agent
=====

    vx agent <command>

Manages build agents: machines running `VertexAgent` that stay connected to the server and take jobs from it. Agents
are shared by every project, so agent commands are for server admins. Plain `vx agent` (or `vx agents`) lists them.
See [Build agents](Build-Agents).

Agent add
---------

    vx agent add [--server] [--verbose]

Makes a token for a new build agent and prints the one line to run on its machine,
`VertexAgent --server <server> --token <token>`. The token is shown only this once. Running that line enrolls the
machine: the agent checks the token with the server, saves both, and connects. It names itself after the machine (its
host name in lowercase, with `-2`, `-3`, ... when another agent has that name) and joins the pools for its OS and CPU
type (`windows`, `x64`). Until then it's listed as `new-xxxxxx`, waiting for its machine. Add it to more pools with
[`vx agent pool`](#agent-pool).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Add a build machine, then add it to a pool once it has connected:

    vx agent add
    vx agent pool build-pc-07 ue5

Agent list
----------

    vx agent list [--server] [--verbose]
    vx agents

Lists every agent: online (connected and waiting), busy (working on a job), offline or disabled, its machine, pools,
free disk space (in red under 10% or 20 GB), version, when it was last seen and the job it's working on.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Agent pool
----------

    vx agent pool <name> [pools] [--remove] [--server] [--verbose]

Adds an agent to pools, or takes it out of them with `--remove`. Without pools it shows the agent's pools. A job runs only
on an agent that's in every pool it asks for. Every agent starts in the pools for its OS (`windows`, `linux`, `macos`) and
CPU type (`x64`, `arm64`); take it out of those only if jobs for them shouldn't run there. Pool names are lowercase
letters, digits, `.`, `-`, `_` and `:`; names starting with `agent:` are kept for the pool each agent is in by itself
(`agent:build-01`).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The agent's name. |
| pools | | string | No | The pools to add the agent to, or take it out of. |
| remove | \-r | bool | No | Take the agent out of the pools instead of adding it. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

    vx agent pool build-01 ue5 gpu
    vx agent pool build-01 gpu --remove

Agent disable
-------------

    vx agent disable <name> [--server] [--verbose]
    vx agent enable <name> [--server] [--verbose]

`disable` stops an agent from taking new jobs, e.g. before maintenance. It stays connected and finishes the job it has.
`enable` lets it take jobs again.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The agent's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Agent token
-----------

    vx agent token <name> [--server] [--verbose]

Gives an agent a new token and prints the line to start it with. The old token stops working at once, and a running
agent disconnects and says why. Use it when a token may have leaked, or to move the agent to another machine.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The agent's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Agent remove
------------

    vx agent remove <name> [--server] [--verbose]

Removes an agent. Its token stops working, it disconnects, and the job it was working on goes back in the queue for
another agent.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The agent's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Agent test
----------

    vx agent test [name] [--project] [--server] [--verbose]

Sends a test job and waits up to 30 seconds for an agent to report it back, which checks the whole path: the job is
queued (`job.created` in the project's events), handed to a connected agent, and reported finished. Without a name any
connected, enabled agent takes it. It fails at once, saying why, when no agent could take it.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | No | Send the test job to this agent only. |
| project | \-p | string | No | The project the test job is recorded in. Defaults to the current workspace's project. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

    vx agent test
    vx agent test build-01 --project game

Branch
======

    vx branch [name] [--blank] [--delete] [--force] [--merge-to] [--project] [--server] [--verbose]

Shows, lists, creates or deletes branches. With no name it shows the workspace's current branch and where it merges
to. `vx branch list` lists the project's branches. `vx branch <name>` creates a branch as a copy of the current branch
as last submitted: the server copies the file list, so nothing is uploaded. Outside a workspace, a new branch copies
`main`. See [Branching and merging](Branching-and-Merging).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| blank | | bool | No | Creates the branch with no files, instead of a copy of the current branch. |
| delete | \-d | bool | No | Deletes the branch instead of creating it. |
| force | \-f | bool | No | Deletes without asking for confirmation. |
| merge-to | | string | No | Merges every revision on the branch into this branch automatically (e.g. `release-1.0` into `release-2.0`). Sets it on a new branch or changes it on an existing one; `none` stops it. |
| name | | string | No | The branch to create, change or delete, or `list`. Omit it to show (or with `--merge-to`, change) the current branch. |
| project | \-p | string | No | The project. Defaults to the current workspace's project. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Creating a branch doesn't switch to it. Run `vx switch <name>` afterwards._

_Note: Unsubmitted changes stay behind in the workspace and don't go onto the new branch. `vx branch` warns when
there are any._

_Warning: `vx branch -d` deletes the branch on the server for everyone, together with its revisions, and asks for
confirmation first unless `--force` is given. Merge anything you want to keep first. A branch that other branches were
created from or merge into can't be deleted._

### Deleting the default branch (and the project)

The project's default branch, the one `vx init` created (usually `main`), can only be deleted while it's the project's
last branch, and deleting it deletes the whole project: every revision, lock and access grant. Delete the other
branches first; `vx branch -d main` lists them while any remain. It needs manage access, like any branch delete, and
asks for confirmation (or `--force`). Run from the project's workspace, the workspace's `.vx/` folder is removed
afterwards and its files stay where they are, so `vx init` can start a new project there. A branch another project
takes its files from (see [`vx upstream`](#upstream)) can't be deleted until that project runs `vx upstream clear`.

_Note: Storage isn't freed at once. Content only the deleted project used is removed by the server's garbage
collection, normally two to three weeks later (see [Storage](Storage#garbage-collection))._

### Merge chains

`--merge-to` gives a branch a merge target. Every revision submitted (or merged) onto the branch is then merged on
into its target by the server, hop by hop, so `release-1.0 → release-2.0 → main` carries a fix from the oldest release
to `main` with one submit. A hop stops at the first conflict, lock or empty merge; the revision that started the chain
stands either way, and the next revision on the branch retries the missed hop. `vx submit` prints every hop. Targets
must share history with the branch, and loops are refused.

#### Examples

Show the current branch:

    vx branch

List every branch of the project:

    vx branch list

Create a branch from the current one, then switch to it:

    vx branch feature-x
    vx switch feature-x

Create an empty branch:

    vx branch experiment --blank

Make every fix on `release-1.0` flow on to `release-2.0`:

    vx branch release-1.0 --merge-to release-2.0

Stop the current branch's merge chain:

    vx branch --merge-to none

Delete a branch without the confirmation prompt:

    vx branch -d feature-x -f

Delete a project: remove its other branches, then its default branch:

    vx branch -d feature-x
    vx branch -d main

Clear
=====

    vx clear

Clears the console window. `vx cls` does the same. Mostly useful in the interactive session (`vx` with no command).

Clone
=====

    vx clone <project> [path] [--branch] [--parallel] [--server] [--verbose]

Makes a folder (by default the current one) a workspace of a project that already exists on the server, and
downloads the branch's latest files into it.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| branch | \-b | string | No | The branch to follow. Defaults to `main`. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| path | | string | No | Folder to clone into. Defaults to the current folder. |
| project | | string | Yes | The name of the project on the server. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Files already in the folder are never overwritten. A file identical to the server's is adopted as is; one that
differs is reported as a conflict._

_Note: Running it again in a folder already cloned from the same branch finishes an interrupted download, the same as
`vx sync`._

#### Examples

Get the `game` project into the current folder:

    vx clone game

Get the `feature-x` branch into another folder:

    vx clone game D:/Work/Game -b feature-x

Config
======

    vx config [key] [value] [--unset] [--server] [--verbose]

Shows or changes settings for every `vx` command on this machine. With no key it lists every setting and where the
server address in use comes from. Today the only key is `server`, the default server used when neither `--server`
nor the workspace names one. Settings are saved in `~/.vertex/config.json`.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| key | | string | No | The setting to show or change. Lists every setting when omitted. |
| server | \-s | string | No | The server address to use. |
| unset | | bool | No | Removes the saved value. |
| value | | string | No | The new value. Shows the current value when omitted. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Show every setting:

    vx config

Use a team server by default:

    vx config server https://vertex.example.com

Go back to the built-in default (`http://127.0.0.1:5000`):

    vx config server --unset

Fetch
=====

    vx fetch [project] [--branch] [--parallel] [--server] [--verbose]

Run outside a workspace, it first links the current folder to a project without downloading any files: like
`vx clone`, but in place and with nothing downloaded. Use it to work on a large project (change its branches,
upstream or access, or submit new files) without getting hundreds of thousands of files first.

In a workspace, it shows the revisions submitted to the workspace's branch since your last sync (number, author, files and message,
newest last) without downloading or changing any file, then brings file locks up to date: files others have locked
become read-only, as `vx status` would make them. It never scans the workspace, so it's quick and safe to run any
time. Run `vx sync` to get the revisions it lists.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| branch | \-b | string | No | Outside a workspace: the branch to follow. Defaults to `main`. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| project | | string | No | Outside a workspace: the project to link the folder to. Defaults to the folder's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: A linked folder has no files yet, and nothing counts as deleted. New files can be submitted as usual. To change
a file the server already has, run `vx sync` first: a submit of a file you never downloaded is refused as out of date,
so nothing is overwritten. `vx sync` downloads the whole branch when you want the files._

_Note: It lists the 20 newest revisions and says how many older ones it left out. A workspace that hasn't finished a
sync (none yet, or the last one left conflicts) gets one line with the branch's latest revision instead._

_Note: Like `vx sync`, it ends with a line when the branch's upstream has revisions it hasn't taken in._

#### Examples

See what others submitted before syncing:

    vx fetch
    vx sync

Link a new folder to the `UE5` project without downloading its files:

    mkdir UE5
    cd UE5
    vx fetch

Link the current folder to the `release` branch of `UE5`:

    vx fetch UE5 -b release

Group
=====

    vx group <command>

Manages groups of users. Access granted to a group applies to all its members, so grant a group once and then add
and remove people. Group commands are for server admins.

Group add
---------

    vx group add <group> <users> [--server] [--verbose]

Adds one or more users to a group.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| group | | string | Yes | The group's name. |
| server | \-s | string | No | The server address to use. |
| users | | string | Yes | One or more usernames. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Add two artists:

    vx group add artists alice bob

Group create
------------

    vx group create <group> [--server] [--verbose]

Creates a group. Group names share one namespace with usernames.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| group | | string | Yes | The group's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Group delete
------------

    vx group delete <group> [--force] [--server] [--verbose]

Deletes a group and the access it gave.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| force | \-f | bool | No | Deletes without asking for confirmation. |
| group | | string | Yes | The group's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Warning: Members lose any access that came only from this group._

Group list
----------

    vx group list [group] [--server] [--verbose]

Lists all groups, or one group's members.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| group | | string | No | A group to list the members of. Omit it to list all groups. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Group remove
------------

    vx group remove <group> <users> [--server] [--verbose]

Removes one or more users from a group.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| group | | string | Yes | The group's name. |
| server | \-s | string | No | The server address to use. |
| users | | string | Yes | One or more usernames. |
| verbose | \-v | bool | No | Displays verbose output. |

Info
====

    vx info [--server] [--verbose]

Shows the server's address and where that address came from, its version, its status and latency, and who you're
logged in as. Works without logging in, so it's the first thing to run when something can't connect.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Init
====

    vx init [--branch] [--path] [--project] [--template] [--upstream] [--read-only] [--parallel] [--server] [--verbose]

Creates a project on the server, named after the folder, with a default branch, then makes the folder its workspace
(a `.vx/` folder at its root). Nothing is uploaded until the first `vx submit`. When it recognizes the project type it
also writes a starter `.vxignore`, unless the folder already has a `.gitignore`, which Vertex then uses instead (see
[Ignore rules](Ignore-Rules)).

With `--upstream`, the new branch takes its files from a branch of another project, such as a game built on a studio
engine. The server copies the upstream's files onto the branch as its first revision (no content is copied, only the
file list), and they are downloaded into the folder next to the files already there. See
[Sharing an engine across projects](Branching-and-Merging#sharing-an-engine-across-projects).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| branch | \-b | string | No | The project's default branch. Defaults to `main`. |
| parallel | | int | No | With `--upstream`: the number of parallel downloads. Defaults to the number of processors. |
| path | | string | No | The folder to make the workspace. Defaults to the current folder. |
| project | \-p | string | No | The project's name. Defaults to the folder's name. |
| read-only | | bool | No | With `--upstream`: refuses submits to the upstream's files in this project, so they're only changed upstream. |
| server | \-s | string | No | The server address to use. |
| template | | string | No | Starter `.vxignore` to write (e.g. `unreal`), or `none`. Detected from the folder by default; none is detected when the folder has a `.gitignore`. |
| upstream | | string | No | The branch to take the project's files from, as `<project>/<branch>` (e.g. `UE5/release`). A bare project name means its `main`. You need read access to it. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: The server comes first: if it can't be reached, the name is taken or the upstream can't be read, nothing is
created locally. To link a folder to a project that already exists, use `vx clone`._

_Note: With `--upstream`, files already in the folder are never overwritten: one identical to the upstream's is kept
without downloading it, and one that differs is reported as a conflict, the same as `vx clone`._

#### Examples

Start a project from the current folder and submit it:

    vx init
    vx submit -m "First"

Start a project with a different name and no ignore template:

    vx init -p shooter --template none

Start a game on the studio engine's release branch, in a folder that holds the game's own files:

    vx init --upstream UE5/release

Locks
=====

    vx locks [paths] [--parallel] [--server] [--verbose]

Lists who has which files locked on the workspace's branch, and on which machine. See [File locking](Locking).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| paths | | string | No | Files or folders to show locks for. Defaults to the whole workspace. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

See who is working in the maps folder:

    vx locks Content/Maps

Login
=====

    vx login [server] [--username] [--password-stdin] [--verbose]

Logs in to a server and saves the login in `~/.vertex/credentials` for later commands, one login per server. Every
command except `vx info` and `vx login` needs a login.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| password-stdin | | bool | No | Reads the password from standard input, for scripts and CI. |
| server | | string | No | The server to log in to. Defaults to the workspace's server, then `vx config server`. |
| username | \-u | string | No | The username. Prompted for when omitted. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: On Windows the saved token is encrypted with DPAPI; elsewhere the file is readable only by you (mode 600).
`VX_CONFIG_DIR` moves the folder._

#### Examples

Log in to the default server:

    vx login

Log in to a team server as `alice`:

    vx login https://vertex.example.com -u alice

Log in from a CI job:

    echo "$VX_PASSWORD" | vx login -u ci-bot --password-stdin

Logout
======

    vx logout [server] [--verbose]

Revokes the saved login on the server and forgets it.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | | string | No | The server to log out of. Defaults to the workspace's server, or `http://127.0.0.1:5000`. |
| verbose | \-v | bool | No | Displays verbose output. |

Merge
=====

    vx merge [source] [--into] [--message] [--take-source] [--keep-target] [--parallel] [--server] [--verbose]

Merges another branch's changes into the workspace's branch (or into `--into`) as one revision. It runs entirely on
the server, so nothing is downloaded. Every file changed on the source since the last merge between the two branches
is taken. It works between any branches that share history: a parent and child in either direction, or siblings.
Run `vx sync` afterwards to get the result. See [Branching and merging](Branching-and-Merging).

`vx merge upstream` takes in the new revisions of the branch's upstream (a branch of another project, see
[`vx upstream`](#upstream)), and `vx merge --into upstream` sends the branch's own changes to the upstream's files back
to it.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| into | | string | No | The branch to merge into, or `upstream`. Defaults to the workspace's branch. |
| keep-target | | bool | No | For files changed on both branches, keep the target branch's version. |
| message | \-m | string | No | Describes the merge revision. Defaults to "Merge <source> into <target>". |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| server | \-s | string | No | The server address to use. |
| source | | string | No | The branch whose changes to take in: a branch of this project, `upstream`, or another project's branch as `<project>/<branch>`. Defaults to the workspace's branch when `--into` is given. |
| take-source | | bool | No | For files changed on both branches, use the source branch's version. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Files changed on both branches refuse the whole merge and are listed, unless `--take-source` or `--keep-target`
picks a side. Vertex merges whole files, never their content._

_Note: Files locked on the target branch block a merge that would change them._

_Note: If the target branch has a merge target of its own, the merge carries on down the chain, and every hop is
printed._

_Note: `vx merge --into upstream` only sends the files the upstream owns (see `vx upstream set --paths`), and only
once the branch has taken in the upstream's latest revisions: run `vx merge upstream` first. Pulling needs read access
to the upstream's project, and pushing needs write access to it._

#### Examples

Bring a feature branch into the current branch:

    vx merge feature-x

Merge it into `main` from anywhere in the workspace, letting the feature branch win on conflicts:

    vx merge feature-x --into main --take-source

Take in the engine's new revisions, then send this game's engine fixes back:

    vx merge upstream
    vx merge --into upstream

Passwd
======

    vx passwd [--server] [--verbose]

Changes your password. It asks for the current password and the new one. Your other devices are logged out; this one
stays logged in.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Revert
======

    vx revert <paths> [--parallel] [--server] [--verbose]

Discards local changes. Modified and deleted files get the content they had at the last submit or sync back from the
server, moved files go back to where they were, and their locks are released. New files are left alone, because the
server has no copy to restore.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| paths | | string | Yes | Files or folders to revert. Use `.` for every change in the current folder. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Warning: Local changes to the reverted files are gone for good. Vertex keeps no local history._

#### Examples

Throw away changes to one asset:

    vx revert Content/Hero.uasset

Throw away every change in the current folder:

    vx revert .

Service
=======

    vx service <command>

Manages service accounts: logins for programs such as the mirror (`VertexMirror`) or a build agent. Their tokens last
until revoked instead of expiring when idle. A service account is a user, so give it project access with
`vx access grant`. Service commands are for server admins.

Service create
--------------

    vx service create <name> [--display-name] [--label] [--server] [--verbose]

Creates a service account and prints its first token. The token is shown only this once.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| display-name | | string | No | The name shown on its revisions. Defaults to the name. |
| label | | string | No | A label for its first token, e.g. where it runs. Defaults to `default`. |
| name | | string | Yes | The service account's name, e.g. `vertex-mirror`. Shares one namespace with users and groups. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Make a login for the mirror and let it submit to `game`:

    vx service create vertex-mirror
    vx access grant vertex-mirror write --project game

Service list
------------

    vx service list [--server] [--verbose]

Lists every service account and its tokens (ids and labels, never the secrets).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Service token
-------------

    vx service token <name> [--label] [--server] [--verbose]

Makes another token for a service account, shown only this once. Use it to rotate a token without downtime: make a new
one, switch the program over, then revoke the old one.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| label | | string | No | A label for the token, e.g. where it runs. Defaults to `default`. |
| name | | string | Yes | The service account's name. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

Service revoke
--------------

    vx service revoke <name> [--token] [--server] [--verbose]

Revokes one of a service account's tokens, or all of them. Programs using a revoked token fail on their next call.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The service account's name. |
| server | \-s | string | No | The server address to use. |
| token | | guid | No | Revoke only this token (its id from `vx service list`). Without it, every token of the account is revoked. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Rotate the mirror's token:

    vx service token vertex-mirror --label new-host
    vx service list
    vx service revoke vertex-mirror --token <old token id>

Status
======

    vx status [--limit] [--force] [--path] [--parallel] [--server] [--verbose]

Shows files added, modified, deleted and moved since the last submit or sync, and updates locks: changed files are
locked, files no longer changed are released, and files others hold become read-only. It trusts each file's size and
timestamp and only re-hashes files whose stats changed, so it stays fast on large trees. It still works offline; it
just says it couldn't update locks.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| force | \-f | bool | No | Re-hashes every file instead of trusting size and timestamp. |
| limit | | int | No | The maximum number of changes to display. Defaults to 25. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| path | | string | No | A folder inside the workspace to run in. Defaults to the current folder. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: A file locked by someone else is shown with `!` and the command that resolves it, for example
`! Modified  Maps/City.umap  (locked by alice on DESKTOP-7; wait for them to submit it, or run 'vx revert
Maps/City.umap' to drop your change)`._

Submit
======

    vx submit [paths] [--message] [--merge-to] [--parallel] [--server] [--verbose]

Submits the workspace's changes as one revision (`#N`): every added, modified, deleted and moved file in the current
folder (or the named paths), the way `vx status` lists them. Locks on the submitted files are released.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| merge-to | | string | No | After submitting, also merge the branch into this one. Files changed on both stop the merge, not the submit. |
| message | \-m | string | Yes | What changed, shown in the project's history. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| paths | | string | No | Files or folders to submit. Defaults to every change in the current folder. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Refused when a file changed on the server since your last sync (run `vx sync`, then submit again) or when
someone else holds a lock on it._

_Note: A submit can hold at most 250,000 files. Submit a folder at a time for more._

### What gets uploaded

Each changed file is split into chunks, and only chunks the server doesn't already store are sent. Unchanged parts of
a large asset, files that exist elsewhere in the project, and a re-submit after an interrupted upload cost almost
nothing. See [Storage](Storage).

#### Examples

Submit everything:

    vx submit -m "Add jump animation"

Submit one folder:

    vx submit -m "New level" Content/Maps

Submit a fix and merge it into `main` in one step:

    vx submit -m "Fix jump" --merge-to main

Switch
======

    vx switch <branch> [--parallel] [--server] [--verbose]

Switches the workspace to another branch of its project. Only files whose content differs between the two branches
are downloaded, files the new branch doesn't have are removed, and the workspace follows the new branch from then on.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| branch | | string | Yes | The branch to switch the workspace to. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Refused while there are local changes, so nothing is lost or carried between branches. Submit or revert them
first._

_Note: The workspace switches to the new branch before the files are downloaded. If the command is interrupted,
`vx sync` finishes the job._

#### Examples

Switch to a feature branch:

    vx switch feature-x

Sync
====

    vx sync [--revision] [--clean] [--parallel] [--server] [--verbose]

Gets the files changed on the branch since the last sync, or with `--revision` the files as of that revision (older
or newer). Files that differ are downloaded, reusing any chunks the local copy already has, and files that don't
exist at the target are removed.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| clean | \-c | bool | No | Makes the workspace match the server exactly: deletes new files the server doesn't have and restores edited, deleted and moved files, releasing their locks. Files `.vxignore` matches are left alone. |
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| revision | \-r | string | No | The revision to sync to, e.g. `120` or `#120`. Defaults to the branch's latest. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

_Note: Local changes are never overwritten (unless you pass `--clean`). Files changed both locally and on the server are
reported as conflicts, with the command that resolves each one._

_Warning: `--clean` discards every local change in the workspace, new files included, for good. Vertex keeps no local
history. Run `vx status` first to see what would go._

_Note: When the branch has an upstream with revisions it hasn't taken in yet, sync ends with a line saying so and
naming `vx merge upstream`._

#### Examples

Get the latest:

    vx sync

Go back to how the branch looked at revision 120:

    vx sync -r 120

Throw away everything done locally and match the server exactly:

    vx sync --clean

Unlock
======

    vx unlock <paths> [--parallel] [--server] [--verbose]

Releases locks held somewhere else: your own from a workspace that no longer exists, or anyone's for people with manage access.
This workspace's own locks are released by submitting or reverting the files.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| parallel | | int | No | The number of parallel operations to perform. Defaults to the number of processors. |
| paths | | string | Yes | Files or folders whose locks to release. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Release a map left locked by a machine that was reinstalled:

    vx unlock Content/Maps/City.umap

Upstream
========

    vx upstream [--json] [--server] [--verbose]

Shows where the workspace's branch takes its files from: its upstream, a branch of another project such as a studio
engine. The branch holds its own copy of the upstream's files, takes the upstream's new revisions with
`vx merge upstream`, and sends its own changes to them back with `vx merge --into upstream`. This shows the upstream
revision the branch has taken in, how many came after it, and how many of the upstream's files differ between the two.
See [Sharing an engine across projects](Branching-and-Merging#sharing-an-engine-across-projects).

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| json | | bool | No | Prints the upstream as JSON (project, branch, the revision taken in, the latest, and how far behind), for build scripts. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

See how far behind the engine this branch is:

    vx upstream

Stamp a build with the engine revision it was made from:

    vx upstream --json

Upstream set
------------

    vx upstream set <upstream> [--read-only] [--writable] [--paths] [--server] [--verbose]

Takes the workspace branch's files from another project's branch, replacing any upstream it had, or changes how. Only
the link is stored: run `vx merge upstream` next to take the upstream's files in. Files both branches already have
with different content are listed then for you to settle with `--take-source` or `--keep-target`. Needs manage access
to this project and read access to the upstream's.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| paths | | string | No | The folders and files the upstream owns, comma-separated (e.g. `Engine,Templates`), or `auto` for its top-level ones (the default). Only these are sent up by `vx merge --into upstream`, and only these are protected by `--read-only`. |
| read-only | | bool | No | Refuses submits to the upstream's files on this branch, so they're only changed upstream. Fixes the list of the upstream's top-level folders at that moment, unless `--paths` gives one. |
| server | \-s | string | No | The server address to use. |
| upstream | | string | Yes | The branch to take files from, as `<project>/<branch>` (e.g. `UE5/release`). A bare project name means its `main`. |
| verbose | \-v | bool | No | Displays verbose output. |
| writable | | bool | No | Allows changing the upstream's files on this branch again (the default). |

_Note: Branches made from this one with `vx branch` get the same upstream, as far along it as this branch was._

#### Examples

Follow the studio engine's release branch:

    vx upstream set UE5/release
    vx merge upstream

Stop people from changing engine files in the game:

    vx upstream set UE5/release --read-only

Upstream clear
--------------

    vx upstream clear [--server] [--verbose]

Stops the workspace's branch from taking files from its upstream. The files and their history stay; the branch just
no longer takes in or sends changes. An upstream branch can't be deleted while branches take files from it, so this is
also the first step before deleting one.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

User
====

    vx user <command>

Manages users. User commands are for server admins. Users are never deleted, because history refers to them; disable
them instead.

User add
--------

    vx user add <name> [--admin] [--display-name] [--email] [--password-stdin] [--server] [--verbose]

Adds a user with an initial password, which is prompted for. They log in with `vx login -u <name>` and can change it
with `vx passwd`.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| admin | | bool | No | Makes the user a server admin. |
| display-name | | string | No | The name shown to other people. Defaults to the username. |
| email | | string | No | The user's email address. |
| name | | string | Yes | The user's username. |
| password-stdin | | bool | No | Reads the initial password from standard input instead of prompting. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

#### Examples

Add an artist:

    vx user add alice --display-name "Alice Smith"

User admin
----------

    vx user admin <name> [--remove] [--server] [--verbose]

Makes a user a server admin, or removes it with `--remove`. Server admins manage users and groups and have admin
access to every project.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The user's username. |
| remove | | bool | No | Removes server admin instead of granting it. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

User disable
------------

    vx user disable <name> [--server] [--verbose]

Stops a user from logging in and ends their logins. Their revisions and history stay.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The user's username. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

User enable
-----------

    vx user enable <name> [--server] [--verbose]

Lets a disabled user log in again.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| name | | string | Yes | The user's username. |
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |

User list
---------

    vx user list [--server] [--verbose]

Lists all users.

| Parameter | Short hand | Type | Required | Description |
|---|---|---|---|---|
| server | \-s | string | No | The server address to use. |
| verbose | \-v | bool | No | Displays verbose output. |
