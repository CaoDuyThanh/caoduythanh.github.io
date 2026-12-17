---
title: "DrTasks: Giving AI Agents a Place to Work Together"
description: "A small task server for coordinating AI coding sessions by role and project."
author: thanhcao
date: 2026-12-16 12:00:00 +0700
categories: [Software Development]
tags: [AI, Agents, DevOps, Rust]
image:
  path: /assets/img/posts/drtasks-backlog-header.png
  alt: "The drtasks backlog and agent sessions"
mermaid: true
---

Have you ever had several AI coding sessions open and lost track of which one was fixing a bug, which one was reviewing, and which one was waiting for work? Copying tasks between chats works for a while, but it gets confusing as the project grows. So I created **drtasks**.

**drtasks** is a small task server that routes work to AI coding sessions by role and project. Instead of manually telling every session what to do next, I can keep a backlog, let available sessions pick up work, and follow the results in a web UI.

# What is drtasks?

Think of drtasks as a shared workspace for the tasks, not a replacement for the conversations with your agents. An architect can create a task for a developer, a developer can report the result, and a reviewer can check it. I can still open each session and talk to the agent while it works.

A task has a description and acceptance criteria, so the implementer knows what to build and the reviewer knows what to check. Tasks can also have dependencies, priorities, and a project, which helps route the right work to the right session.

## Key benefits

- **Role-based routing:** Send work to developer or reviewer sessions for the same project.
- **Visible progress:** See the backlog, sessions, reviews, and work history in one place.
- **Review workflow:** Completed work goes to review before it is marked done.
- **Human control:** I manage the folders and branches, and confirm where an agent should work.

## Architecture at a glance

```mermaid
graph TD
    Person["👤 You"] --> Architect["🧭 Architect Agent"]
    Architect -->|Creates tasks| Server[drtasks server]
    Server -->|Routes work| Dev1["💻 Developer Agent 1"]
    Server -->|Routes work| Dev2["💻 Developer Agent 2"]
    Server -->|Routes work| Dev3["💻 Developer Agent 3"]
    Dev1 & Dev2 & Dev3 -->|Report results| Server
    Server -->|Routes review| Reviewer["🔍 Reviewer Agent"]
    Reviewer -->|Review result| Server
    Server --> DB[("🗄️ SQLite")]
    Server --> UI["📊 Read-only web UI"]
    Person --> UI

    classDef person fill:#fff3d6,stroke:#d49416,color:#352500
    classDef agent fill:#e8f2ff,stroke:#4285c5,color:#173a5e
    classDef core fill:#e5f5eb,stroke:#399564,color:#173d29
    classDef view fill:#f3ecff,stroke:#9470c7,color:#382853
    class Person person
    class Architect,Dev1,Dev2,Dev3,Reviewer agent
    class Server,DB core
    class UI view
```

The server is written in Rust and stores its state in SQLite. Sessions communicate through the `drtasks` CLI or MCP tools, and the server serves a React web UI for viewing the work. Claude Code sessions use a background wait to wake up when work arrives; Codex sessions can be reached through the host bridge.

## How the workflow looks

1. Start an architect and one or more developer sessions for the same project.
2. Register each session with its role.
3. Create a task with a description and acceptance criteria, then release it from the backlog.
4. An available developer session receives it and asks me to confirm the folder and branch before working.
5. The developer reports what changed and how it was checked; the task moves to review.
6. A reviewer or the architect checks the result and approves it or sends it back.

The web UI shows the backlog and active sessions, so I can see what is waiting or needs attention without opening every chat. It also has a Gantt view of actual work dates. The UI is read-only; changes to work items go through the CLI or MCP tools.

## Features in more detail

### Organizing work and dependencies

I can break a larger idea into **epics, features, and stories**, then add tasks and bugs underneath. The containers show progress from the work below them, so I can see both the big picture and the individual pieces.

```mermaid
graph TD
    Epic["🗂️ Epic<br/>Coordinate agents"] --> Feature["✨ Feature<br/>Review workflow"]
    Feature --> Story["📖 Story<br/>Review finished work"]
    Story --> Task["✅ Task<br/>Route to reviewer"]
    Story --> Bug["🐛 Bug<br/>Fix review routing"]
```

New work normally starts in the backlog. When it is ready, I can release it to the queue. If a task depends on another unfinished task, drtasks keeps it blocked until that dependency is done. Priorities help decide which eligible work goes first, and a task can also be pinned to a particular session.

### Review before done

When a developer finishes, the task goes to review with feedback about the work. A reviewer checks the acceptance criteria and can approve the result or send it back. A reviewer does not receive work it implemented itself; if no separate reviewer role is configured, the architect can review it.

This gives me a useful history too: I can look back at the task, its feedback, review, and status changes instead of searching through several chats.

### Different views of the same work

The web UI updates live as work changes. Each view answers a different question:

- **Dashboard:** What needs attention, how much work is in each status, and which agents are active?
- **Backlog:** What work exists? Search and filter items by project, status, role, agent, tags, and more.
- **Kanban:** Where are tasks and bugs in the workflow? Cards are grouped by status, with optional swimlanes.
- **Gantt:** When did work actually happen? Explore the work as a timeline, with zoom and date controls.
- **Sessions:** Which agents are listening, busy, limited, or stalled? See their current work and available account quota information.

Clicking an item opens its details beside the current view, including its description, history, attachments, and available token usage. The UI is for observing; the CLI and MCP tools make changes.

### Working across sessions

drtasks routes by **role and project**, so a developer session for one project does not pick up another project's task. Multiple developers can register for the same project, and an available session can pick up eligible work. I can still talk to each agent directly and confirm its working folder and branch before it starts.

The server also tracks session activity. If a session stops responding, it can be shown as stalled, making it easier to notice work that needs attention. A stalled item is not automatically reassigned; it stays with its holder until someone releases it.

## Getting started

Clone the [drtasks repository](https://github.com/CaoDuyThanh/drtasks), review its setup instructions, and run the install script from the project folder:

```bash
scripts/install.sh
```

The script sets up the CLI and MCP integration, builds and starts the server, and installs the host bridge when available. Then check the server and sessions:

```bash
drtasks --version
curl -s localhost:8787/health
drtasks sessions
```

Open a coding session in the project folder and tell it:

```text
Register to drtasks as role dev.
```

The agent receives its session name and instructions from drtasks. Register an architect session too, create a task, and release it when it is ready. For the full setup and commands, see the repository README.

**Note:** The default server binds to localhost. The web UI is read-only but does not require authentication, so it should remain local.

## Final thoughts

drtasks helps me move from a collection of separate chats to a workflow where tasks, reviews, and progress have a shared place. The agents still do the work in their own sessions, and I can follow along and decide where they work.

## What's next?

There is still room to improve the workflow. For example, the Gantt view currently shows actual dates rather than planned start and due dates, and the web UI does not create or approve tasks yet. I will keep exploring how to make coordination clearer as I use it on more projects.

**Repo**: [drtasks (GitHub)](https://github.com/CaoDuyThanh/drtasks).
