A **build agent** is a machine running `VertexAgent` that stays connected to the Vertex server and takes jobs from it.
Agents are how Vertex will build your project, run its tests and package it. Today they connect, wait for jobs and run
the built-in test job; build definitions, logs and artifacts come next.

Agents are shared by every project on the server, and server admins manage them with [`vx agent`](Commands#agent) or
the **Agents** section of the desktop app and web UI, which updates live as agents connect, disconnect and take jobs
(see [server events](Events#server-events)).

## Adding an agent

1. On any machine with `vx`, as a server admin:

       vx agent add build-01 --label ue5

   It prints one line, with a token that's shown only this once:

       VertexAgent --server https://vertex.example.com --token vxa_...

2. On the build machine, run that line once. The agent checks the token with the server, saves the server and token in
   `agent.json` in its folder, and connects:

       [12:00:01 INF] Enrolled as build-01 on https://vertex.example.com; saved to C:\ProgramData\VertexAgent\agent.json, so later starts need no arguments.
       [12:00:01 INF] Connected to https://vertex.example.com as build-01 (labels: ue5, windows, x64). Waiting for jobs.

3. Check it from anywhere:

       vx agents
       vx agent test build-01

The agent's folder is `C:\ProgramData\VertexAgent` on Windows and `/var/lib/vertex-agent` elsewhere. Change it with
`--root <folder>` or `VX_AGENT_ROOT`. On Windows the saved token is encrypted for the machine (DPAPI), so it works for the
service account but not from a copy of the file on another machine; elsewhere the folder and file are readable only by
their owner.

## Running it as a service

After the first start, `VertexAgent` needs no arguments, so it can run unattended:

- **Windows:** `sc.exe create VertexAgent binPath= "C:\Vertex\VertexAgent.exe" start= delayed-auto` then
  `sc.exe start VertexAgent`. A service logs to `logs\agent-*.log` in the agent's folder (14 days are kept).
- **Linux:** a systemd unit with `ExecStart=/opt/vertex/VertexAgent`, `Type=notify` and `Restart=on-failure`.
  Logs go to the journal.

Enroll as the account the service runs as, or pass the same `--root` to both, so the service finds `agent.json`.

## Why agents run on the machine itself

Game builds need GPUs, console SDKs, licensed toolchains and large, warm workspaces: an incremental Unreal build depends on
the intermediate files the last one left. Containers get in the way of all of that, especially on Windows, so agents run
jobs directly on the machine, like Unreal Horde's agents. Containers may come later as an option for Linux-only jobs.

## Labels

Jobs ask for labels, and run only on an agent that has every label they ask for. Each agent has:

- the labels an admin gave it: `vx agent add --label`, `vx agent label build-01 gpu`, or the Agents page;
- its OS (`windows`, `linux`, `macos`) and CPU type (`x64`, `arm64`), which the agent reports itself;
- `agent:<name>`, so a job can ask for one particular machine (`vx agent test build-01` uses it).

## Status

| Status | Means |
|---|---|
| Online | Connected and waiting for a job. |
| Busy | Connected and working on a job. |
| Offline | Not connected, or not heard from for 2.5 minutes. |
| Disabled | Turned off with `vx agent disable`. It may still be connected, but gets no new jobs. |

## What happens when things go wrong

- **The server or network goes away:** the agent reconnects by itself, waiting 1 s, then 2 s, up to a minute between
  tries. It never gives up.
- **An agent disappears in the middle of a job:** the job goes back in the queue when the agent reconnects without it,
  or after 2.5 minutes without word from it, and another agent takes it.
- **The token is replaced or the agent removed:** the agent says so, names the command that fixes it, and tries again
  every 5 minutes, so a service never restarts in a loop.
- **The same token runs on two machines:** the newer connection takes over and the other says another machine is using
  its token. Give each machine its own agent.

## How it works

The agent holds one server stream open (`AgentHub.Listen` in `Agents.proto`, over gRPC-Web like every Vertex client,
so it works through Cloudflare Tunnel and needs no open port on the build machine). The server sends a heartbeat every
30 seconds and ends the stream every 30 minutes so agents spread across server instances; the agent listens again at
once.

Jobs belong to a project and branch. Creating one records `job.created` in the project's [events](Events), which wakes
every server instance; the instance holding an idle agent with the right labels claims the job for it in one statement
and sends it down that agent's stream. The agent reports `running`, then `succeeded` or `failed` (`job.completed`).

Agent tokens (`vxa_...`) log in under their own scheme and reach only the agent connection: they can't read projects or
call anything a user can, and user tokens can't connect as an agent.

Metrics: `vertex_agents_connected`, `vertex_jobs_created_total`, `vertex_jobs_completed_total`,
`vertex_jobs_requeued_total` and `vertex_jobs_queue_wait_seconds`. See [Monitoring](Monitoring).
