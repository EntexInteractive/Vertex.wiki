# Desktop app

The Vertex desktop app does what `vx` does, in a window: get the latest files, see what you changed, submit, and see
who has which file locked. It uses the same login and server as `vx` (`vx login`, `vx config server`), so the two
always agree.

The same app also runs in a web browser, served by the Vertex server itself: see [In the browser](#in-the-browser).

## Logging in

The app opens on a login card. **Server** lists the servers you've used, newest first, with who you're logged in as on
each. Pick one where you're already logged in and the app switches to it straight away; pick any other and log in with
its username and password. **Add a server** takes a new address (`vertex.example.com` means `https://`), which stays on
the list once a login there works. Hover a server and click **×** to take it off the list; its saved login stays, so
`vx` keeps working there. Switching servers changes the default for `vx` too, like `vx config server`.

The list lives in `servers.json` next to the CLI's credentials (`~/.vertex`, or `VX_CONFIG_DIR`). When logged in, the
Account page (bottom of the left column) shows the same list to switch servers, and **Log out**.

## Layout

The **top bar** works like GitHub Desktop's and is the same on every page:

- **Current project**: the project everything else is about. The list shows every project on the server, with your
  workspaces of each on this computer underneath (branch and folder). Picking a project opens your most recent
  workspace of it; picking a workspace opens that one. If you have none, the Workspace section offers to clone it.
- **Current branch**: with a workspace open, the branch it's on. Picking another switches it and downloads only the
  files that differ (like `vx switch`). Without a workspace it only picks which branch History shows. **New branch…**
  at the bottom of the list makes a branch (see [Branches](#branches)).
- **Sync with server**: downloads the newest revision of the branch and keeps your changes (like `vx sync`). The
  number is how many revisions you don't have yet. The arrow next to it offers **Sync** and **Sync and clean
  workspace**, which first throws away every local change (new files deleted; edited, deleted and moved files
  restored) so the workspace matches the branch exactly, like `vx sync --clean`. It asks first, saying how many
  changes it would discard.
- On the right, with a workspace open: **Refresh** looks for changed files again, **Terminal** opens a terminal in
  the workspace folder (Windows Terminal or PowerShell on Windows, Terminal on macOS), and **Explorer** opens the
  folder in the file manager.

The slim column of icons on the left holds the sections; hover an icon for its name:

| Icon | What it shows |
|---|---|
| Search | Actions, branches and changed files. **Ctrl+K** opens it anywhere. |
| **Workspace** | Your copy of the project on this computer. Only in the desktop app. |
| **History** | The branch's revisions. |
| **Branches** | How the project's branches relate and what waits to be merged. |
| **Users** | Users, groups, service accounts and who can use the project. Only for server admins and people with manage access to the project. |
| **Account** (bottom) | Who you're logged in as, and on which server. |

The status bar at the bottom shows the connection on the left and, on the right, the app's version (*Client*, or *Web*
in the browser) and the server's. Hovering them explains when the two differ.

## Workspace

Two tabs, each with the list on the left and the selected file on the right. The right side has a **Diff** tab
(coming soon) and a **Details** tab.

- **Changes**: the files you added, edited, moved or deleted. Every change starts checked; uncheck what shouldn't go
  in, describe the change and submit (like `vx submit`). Right-click a file to revert it, or use the undo button above
  the list to revert everything.
- **Files**: the whole project as a folder tree. Each file shows its state, and folders count what's inside them:

  | Mark | Meaning |
  |---|---|
  | **A** / **M** / **D** / **R** | You added, modified, deleted or moved the file. |
  | ⬇ *newer* / *new* / *deleted* | The server has a newer version, a new file, or deleted it. Sync with server brings it. |
  | 🔒 *name* | Someone else holds the lock; the file is read-only here until they submit or revert. |
  | 🔒 (purple) | You hold the lock, because you changed the file. |

  The **Edited**, **Out of date** and **Locked** filters list only those files. Select a locked file to release a lock
  someone left behind (like `vx unlock`; other people's locks need manage access).

## History

The branch in the top bar's revisions, newest first, like Perforce's history: revision, description, who submitted it,
when, and how many files. Expand a revision (click the arrow, or press Right) to list its files; select a file for
its **Diff** (coming soon) and **Details**. *Your files* marks the revision your workspace is at, and the highlighted
revisions above it are the ones Sync with server would bring.

## Branches

A graph of the project's branches, each under the branch it was made from (like Perforce's stream graph). Between every
two related branches run two arrows, one each way, showing what merging in that direction (`vx merge <source> --into
<target>`) would do right now:

| Mark | Meaning |
|---|---|
| Purple box | A branch of this project (*from #12* is the revision it was made at). |
| Blue box | An upstream: a branch of another project this one takes its files from (`vx upstream`). |
| Green arrow | Revisions are waiting to go that way, and the merge would go through without conflicts. |
| Red arrow | Revisions are waiting, but files changed on both branches: the merge needs `--take-source` or `--keep-target`. |
| Grey arrow | Nothing to merge that way (or, into an upstream, take the upstream's revisions in first). |
| Solid arrow | Merged by hand with `vx merge`. |
| Dashed arrow | Merged automatically after every revision (`vx branch --merge-to`). |
| Number on an arrow | Revisions waiting to go that way. Hover an arrow for the details. |
| *You* | The branch your workspace is on. |

Arrows connect a branch with the one it was made from, with its merge target, and with its upstream. They run at right
angles with rounded corners, the two arrows of a pair side by side, and each arrowhead touches the branch it points
into. Working out
whether a merge would conflict compares the two branches' files on the server (it never reads file content); the
answer is kept until either branch gets a new revision, so the graph stays quick to open.

The graph takes most of the window and sits in its middle, scrolled to your branch. Drag the background to move
around, and zoom with **Ctrl+wheel** or the buttons in the corner (**Fit** shows the whole graph; the percentage goes
back to 100%). In big projects, type in **Filter branches by name**: only branches whose name contains the text show,
with the branches they were made from (dimmed) up to the root so the tree stays connected. The count reads *12 of 340*,
**Esc** clears it, and each project remembers its filter.

Select a branch for its details (where it came from, where it merges, what waits to be merged each way and the command
that merges it, its upstream) and its recent merges. **Switch to** switches your workspace to it, and **Show history**
shows its revisions without switching.

**New branch** (in the pane's header, under a selected branch as **New branch from here**, in the top bar's branch list
and in search) makes a branch, like `vx branch`: give it a name, pick what it's **Made from** (it starts with that
branch's latest files; nothing is copied, so it's instant) or *Nothing* to start empty, and optionally a branch to
**Merge into automatically** after every revision (`--merge-to`). In the desktop app, **Switch my workspace to it**
switches right after. It needs `manage` access to the project; without it the button explains why it's off. Delete
branches with `vx branch delete` for now.

**Merging**: select a branch and click **Merge incoming changes** in its details (it shows when something waits to
come in from a related branch or an upstream). With several branches waiting, the dialog starts with the one with the
most changes and lets you pick another under **Merge from**. It says what's waiting and whether it would go through,
like `vx merge <source> --into <target>`. Merge writes one revision on the branch on the server; nobody's workspace
changes until they sync. If files changed on both branches, it lists them and writes nothing until you choose: stop,
**keep this branch's version** (`--keep-target`) or **take the incoming version** (`--take-source`); the rest of the
changes come across either way. Afterwards it shows the revision it wrote and how the branch's own automatic merges
carried on, including any that stopped on conflicts or locks. Merging needs `write` access.

What waits is counted by original change, following merges through other branches: in a chain such as release-1.0 ->
release-2.0 -> release-3.0 -> main (fixes merged forward automatically), a fix submitted on release-1.0 that reached
main through the chain doesn't show as waiting between release-1.0 and main.

**Automatic merges**: with `manage` access, the *Merges into* line in a branch's details is a dropdown: pick the branch
every revision should be merged on into after it's submitted (`vx branch --merge-to`), or *Nothing automatically*. A
choice that would merge in a circle is refused with a message saying so. When an automatic merge stops (conflicts or
locked files), merge that arrow by hand to settle it and the chain carries on.

## Users

`vx user`, `vx group`, `vx service` and `vx access` with buttons, as four tables laid out alike. The section only shows
to people who could run those commands: server admins see every tab, people with `manage` access to the current
project see **Groups** (read-only) and **Access**, and nobody else sees the section at all. See
[Permissions](Permissions) for what the levels mean.

- **Users** (server admins): every user with their role (*Server admin*, *User*, *Service* or *Disabled*), when they
  were added and their last login. **Add user** asks for a username, an initial password and, optionally, a display
  name, email and server admin (like `vx user add`). The **…** menu on a row has **Make server admin** or **Remove
  server admin** (`vx user admin`) and **Disable** or **Enable** (`vx user disable` / `enable`). Disabling asks first,
  and the last server admin can't be disabled or lose admin.
- **Groups**: every group with its member count and when it was made. Click a group for its members. Server admins
  can make groups (**New group**, like `vx group create`), add members (several at once, separated by commas or
  spaces) and remove them (`vx group add` / `remove`), and delete a group, which also removes its access to every
  project (`vx group delete`, after a confirmation). People with only `manage` access see the groups and their members
  so they know whom a grant reaches, but can't change them.
- **Services** (server admins): service accounts, the logins programs such as [the mirror](Mirroring) use, with how
  many tokens each has and when one was last used. **New service** makes one with its first token (`vx service
  create`); the token is shown once, with a **Copy** button, and never again. The **…** menu has **Show tokens** (each
  with its label, creation and last use, and a revoke button), **New token…** (`vx service token`), **Revoke all
  tokens…** (`vx service revoke`) and **Disable** / **Enable**. Give a service access to projects in the Access tab.
- **Access** (manage): the users and groups that can see the current project. Each row shows the type (*User*,
  *Service*, *Server admin*, *Disabled* or *Group* with its member count), the last login (for a group, its most
  recent member's), when the access was given and by whom, and the level, like `vx access`. Type a user or group name
  (the list suggests groups, and users for server admins), pick **Read**, **Write** or **Manage**, and click **Give
  access** (`vx access grant`); giving a name that already has access replaces its level. Change a level with the
  dropdown on its row, or click **×** to revoke it after a confirmation (`vx access revoke`). Lowering your own
  `manage` also asks first, because you'd lose the tab. Grants given before the server recorded dates show *—*.

## In the browser

Open the server's address (for example `https://vertex.example.com`) in a browser to get the same app without
installing anything. Log in with the same username and password as `vx login` (there's no server list: the browser
logs in to the server it opened); the login lasts until you log out or
leave it unused for 90 days, and shows in your list of logins as *web browser*.

Everything that doesn't need files on your computer works the same: History, Branches, Users, the project and branch pickers
(which only choose what to show), search and your account. The Workspace section, Sync with server, submitting,
switching and cloning need a workspace, so they're only in the desktop app.

The browser needs the server to use TLS (`VX_TLS_CERT`, see [Configuration](server/Configuration)): without it the
server only speaks HTTP/2 without encryption, which browsers don't support.

See [File locking](Locking) for how locks are taken and released.
