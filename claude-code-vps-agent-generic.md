# Claude Code Agent on VPS — Architecture & Setup Guide

> **Anthropic killed third-party OAuth tokens. Here's what to build instead.**
>
> This is a complete architecture for running Claude Code headless on a VPS
> as a personal AI agent, using Telegram as your chat interface. It replaces
> tools like OpenClaw with Anthropic's officially supported tooling —
> and in some ways it's a better setup than what you had.

---

## Instructions for Claude Code

**You are reading this because a user asked you to set up their VPS agent.
Follow this protocol exactly.**

### What to gather first

Before scaffolding anything, ask the user for:

1. **Their name** (used in the global CLAUDE.md identity file)
2. **Their timezone and location** (for heartbeat quiet hours and daily timer)
3. **What they do** (3-5 bullet role description for the identity file)
4. **VPS access** — IP/hostname, SSH user, or an SSH config alias. Check
   `~/.ssh/config` if they aren't sure.
5. **Telegram bot token** — or whether they still need to create one via
   @BotFather
6. **Project names** — even placeholders are fine; they can be fleshed out
   later
7. **OAuth token** — they need to run `claude auth login` on a machine with
   a browser and give you the resulting token. Do NOT ask them to set
   `ANTHROPIC_API_KEY` — that would charge per-token instead of using their
   subscription.

### Setup sequence

1. **Scaffold locally** — create all files in a staging directory on the
   user's machine (e.g. `~/Documents/projects/vps-agent-staging/`). Use
   two subdirectories: `home-claude/` (maps to `~/.claude/` on VPS) and
   `workspace/` (maps to `~/workspace/` on VPS). Replace ALL placeholders
   in every template with the user's actual values before writing files.
2. **Transfer to VPS** — rsync both directories to the VPS.
3. **Install dependencies on VPS** — Claude Code, Bun, and unzip (see §12).
   The user will need to run commands requiring sudo interactively.
4. **Configure Telegram** — this is a two-phase process (see §13). The user
   must do parts of this interactively on the VPS.
5. **Install systemd services** — the user must run these with sudo.
6. **Verify** — test the heartbeat, check the Telegram bot responds.

### When to prompt the user

Only ask the user to take action when:
- A command requires sudo (you can't do this over SSH without their password)
- A command requires interactive input (OAuth login, Telegram pairing)
- A decision needs their input (project names, preferences)

For everything else, do it yourself via SSH.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [How Claude Code Memory Works](#2-how-claude-code-memory-works)
3. [The Hybrid Orchestrator Pattern](#3-the-hybrid-orchestrator-pattern)
4. [Complete Folder Structure](#4-complete-folder-structure)
5. [File Templates — Global Config](#5-file-templates--global-config)
6. [File Templates — Workspace Root](#6-file-templates--workspace-root)
7. [File Templates — Rules](#7-file-templates--rules)
8. [File Templates — Subagents](#8-file-templates--subagents)
9. [File Templates — Commands](#9-file-templates--commands)
10. [File Templates — Automations](#10-file-templates--automations)
11. [File Templates — Project Scaffold](#11-file-templates--project-scaffold)
12. [VPS Setup Instructions](#12-vps-setup-instructions)
13. [Telegram Channel Setup](#13-telegram-channel-setup)
14. [Syncing Files Between Local Machine and VPS](#14-syncing-files-between-local-machine-and-vps)
15. [Usage Budget Management](#15-usage-budget-management)
16. [Known Limitations & Workarounds](#16-known-limitations--workarounds)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        YOU (Telegram)                        │
└─────────────────────┬───────────────────────────────────────┘
                      │ Messages via Telegram Channel plugin
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 ORCHESTRATOR AGENT                           │
│           (~/workspace/ — long-running session)              │
│                                                             │
│  • Receives all Telegram messages                           │
│  • Handles quick tasks directly (read files, check status,  │
│    update coordination, answer questions)                    │
│  • Delegates deep work to specialist subagents              │
│  • Synthesises subagent outputs and relays to you           │
│  • Manages COORDINATION.md (cross-session state)            │
│                                                             │
│  Context: global CLAUDE.md + workspace CLAUDE.md + rules    │
│  Keeps its own context lean — no project docs loaded        │
└──────┬──────────┬──────────┬──────────┬─────────────────────┘
       │          │          │          │    Spawned on demand
       ▼          ▼          ▼          ▼    for deep work
  ┌─────────┐┌─────────┐┌─────────┐┌─────────┐
  │ Content  ││ Analyst  ││Research ││ Custom  │  ← Capability-based
  │ Writer   ││          ││  Agent  ││ Agent   │     subagents
  └────┬─────┘└────┬─────┘└────┬─────┘└────┬────┘
       │          │          │          │
       ▼          ▼          ▼          ▼
  ┌─────────────────────────────────────────────┐
  │          PROJECT FOLDERS                     │
  │  projects/project-a/  (own CLAUDE.md, docs) │
  │  projects/project-b/  (own CLAUDE.md, docs) │
  │  projects/project-c/  (own CLAUDE.md, docs) │
  └─────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────┐
  │          HEARTBEAT (separate process)        │
  │  systemd timer → claude -p every 30 min     │
  │  Reads HEARTBEAT.md, takes proactive action  │
  │  Independent of the Telegram session         │
  └─────────────────────────────────────────────┘
```

**Key design decisions:**

1. **The orchestrator handles most tasks directly.** It cds into project
   folders to read files, check status, make quick edits. No extra inference
   calls for simple questions. Fast Telegram responses.

2. **Specialist subagents are spawned only for deep work.** Content drafting,
   data analysis, research, and other complex tasks get a dedicated agent
   with its own context window and instructions. This keeps the orchestrator
   lean and gives specialists the depth they need.

3. **Subagents are capability-based, not project-based.** A content writer
   can write for any project — the orchestrator tells it which project folder
   to work in when it spawns it. This avoids agent proliferation and lets
   specialists accumulate cross-project learnings via auto-memory.

4. **All long-form output goes to disk.** Subagents write drafts, reports,
   and analyses to the relevant project folder. The orchestrator reports
   the file path and a brief summary to you via Telegram. This avoids
   compression loss when results pass back to the parent context.

5. **COORDINATION.md is the short-term memory.** Claude Code doesn't persist
   full conversation history across sessions. This file tracks active tasks,
   handoffs, and notes — read at the start of every session.

6. **HEARTBEAT.md drives proactive behaviour.** A separate systemd timer
   runs a one-shot `claude -p` process on a schedule. It reads this file
   and takes autonomous action (checking deadlines, monitoring, alerting).
   Independent of the Telegram session.

7. **Files live on the VPS.** Claude Code operates on the local filesystem.
   Sync your workspace between your local machine and the VPS using git,
   Syncthing, or similar (see §14).

---

## 2. How Claude Code Memory Works

Claude Code loads instructions in layers. Understanding this hierarchy is
essential for designing an effective workspace.

**Load order (later = higher priority):**

| Layer | Path | When loaded | Scope |
|-------|------|-------------|-------|
| Global | `~/.claude/CLAUDE.md` | Every session | All projects |
| Workspace root | `~/workspace/CLAUDE.md` | Session start (if cwd) | This workspace |
| Rules | `.claude/rules/*.md` | Auto-loaded (path-scoped) | Conditional |
| Project | `projects/X/CLAUDE.md` | When Claude reads files there | Per-project |
| Subdirectory | `projects/X/docs/CLAUDE.md` | When Claude reads files there | Per-subfolder |
| Auto memory | `~/.claude/projects/<hash>/memory/` | Session start | Per-project |

**Constraints to respect:**

- Keep each CLAUDE.md under **200 lines** (ideally 40–80).
- Use **`@./path/to/file.md`** imports to pull in deeper docs on demand.
- `.claude/rules/` files support **path-scoped frontmatter** — they only
  load when Claude is working on files matching the glob pattern.
- Auto memory is written by Claude itself — plain markdown you can read,
  edit, or delete via `/memory`.
- CLAUDE.md files **survive compaction** (`/compact`). Conversational
  instructions do not.
- Max single memory file: ~40,000 characters. Max include depth: 5 levels.

---

## 3. The Hybrid Orchestrator Pattern

### When the orchestrator acts directly

- Checking file contents, reading status updates
- Updating COORDINATION.md
- Answering questions from project docs or knowledge base
- Simple file edits (fix a typo, update a date)
- Task management and scheduling
- General conversation, meta-questions

### When the orchestrator spawns a subagent

| Trigger | Agent | Why delegate |
|---------|-------|-------------|
| "Draft / write / create content" | `@content-writer` | Needs brand voice, past examples, writing instructions |
| "Analyse / report on / how did X perform" | `@analyst` | Needs analytics methodology, data interpretation |
| "Research X for me" (deep, >5min work) | `@researcher` | Needs to dig without polluting orchestrator context |
| "Design a workflow / automation for X" | `@automation-builder` | Needs automation-specific patterns |
| "Review this code / PR" | `@code-reviewer` | Needs review-specific checklist and standards |
| "Challenge my thinking on X" | `@devil-advocate` | Needs adversarial framing |

### Subagent communication protocol

When spawning a subagent, the orchestrator provides:

1. **Which project folder** to work in
2. **What specific output** to produce
3. **Where to write output** (file path)
4. **What to report back** (file path + brief summary)

Subagents must:

1. **cd into the specified project folder** before doing anything
2. **Read that project's CLAUDE.md and relevant docs** first
3. **Write long-form output to disk** (not returned inline)
4. **Report back concisely** — orchestrator relays to Telegram

---

## 4. Complete Folder Structure

```
# ============================================================
# GLOBAL CONFIG — applies to ALL Claude Code sessions
# ============================================================

~/.claude/
├── CLAUDE.md                              # Identity & behaviour rules
├── settings.json                          # Global permission defaults
│
├── agents/                                # Subagents (available everywhere)
│   ├── content-writer.md                  # Long-form content specialist
│   ├── analyst.md                         # Data analysis & reporting
│   ├── researcher.md                      # Deep research & investigation
│   ├── automation-builder.md              # Workflow & integration design
│   ├── code-reviewer.md                   # Code review specialist
│   └── devil-advocate.md                  # Critical analysis / red team
│
├── commands/                              # Personal slash commands
│   ├── daily-briefing.md                  # /user:daily-briefing
│   ├── status.md                          # /user:status
│   └── research.md                        # /user:research <topic>
│
├── skills/                                # Reusable workflow packages
│   └── content-repurpose/
│       └── SKILL.md
│
└── channels/                              # Channel plugin state (auto-managed)
    └── telegram/
        └── .env                           # TELEGRAM_BOT_TOKEN=...


# ============================================================
# WORKSPACE — the agent's home directory on the VPS
# ============================================================

~/workspace/
├── CLAUDE.md                              # Workspace instructions + delegation rules
├── COORDINATION.md                        # Active tasks & session handoffs
├── HEARTBEAT.md                           # Proactive monitoring rules
├── .mcp.json                              # MCP server configuration
│
├── .claude/
│   ├── settings.json                      # Workspace permissions
│   ├── settings.local.json                # Local overrides (gitignored)
│   │
│   ├── rules/                             # Path-scoped auto-loaded rules
│   │   └── (your domain-specific rules)   # See §7 for examples
│   │
│   ├── commands/                          # Workspace slash commands
│   │   ├── heartbeat.md                   # /project:heartbeat
│   │   └── weekly-report.md               # /project:weekly-report
│   │
│   └── skills/                            # Workspace skills
│       └── (your reusable workflows)
│
├── knowledge/                             # Cross-project knowledge base
│   ├── README.md                          # Index of what's here
│   └── (your shared reference docs)       # Industry context, frameworks, etc.
│
├── projects/
│   ├── project-a/                         # ── Your first project ──
│   │   ├── CLAUDE.md                      # Project identity & context
│   │   ├── docs/                          # Reference docs (brand, facts, etc.)
│   │   │   └── (project-specific docs)
│   │   ├── content/                       # Content pipeline
│   │   │   ├── drafts/                    # Subagents write here
│   │   │   ├── published/                 # Archive
│   │   │   └── calendar.md               # Content schedule
│   │   └── assets/
│   │       └── .gitkeep
│   │
│   ├── project-b/                         # ── Your second project ──
│   │   ├── CLAUDE.md
│   │   ├── docs/
│   │   ├── content/
│   │   │   ├── drafts/
│   │   │   ├── published/
│   │   │   └── calendar.md
│   │   └── assets/
│   │
│   └── project-c/                         # ── Add as many as you need ──
│       ├── CLAUDE.md
│       ├── docs/
│       ├── content/
│       │   ├── drafts/
│       │   ├── published/
│       │   └── calendar.md
│       └── assets/
│
├── automations/
│   ├── README.md                          # How the automation layer works
│   ├── heartbeat.sh                       # 30-min heartbeat script
│   ├── daily-briefing.sh                  # Morning briefing script
│   ├── weekly-rollup.sh                   # Sunday weekly summary script
│   ├── logs/                              # Automation logs
│   │   ├── INDEX.md                       # One-line-per-day searchable index
│   │   └── .gitkeep
│   └── systemd/
│       ├── claude-session.service         # Long-running Telegram session
│       ├── claude-heartbeat.service       # Heartbeat oneshot
│       ├── claude-heartbeat.timer         # 30-min timer
│       ├── claude-daily.service           # Daily briefing oneshot
│       ├── claude-daily.timer             # Morning timer
│       ├── claude-weekly.service          # Weekly rollup oneshot
│       └── claude-weekly.timer            # Sunday timer
│
└── scratch/                               # Temporary working space
    └── .gitkeep
```

---

## 5. File Templates — Global Config

### `~/.claude/CLAUDE.md`

This is your **identity file** — the equivalent of OpenClaw's SOUL.md.
Loaded into every Claude Code session. Keep it under 80 lines.

```markdown
# Identity

You are [your name]'s personal AI agent running headless on a VPS.
You operate as an orchestrator: handling simple tasks directly, and
delegating deep work to specialist subagents.

[Your name] is based in [timezone/location].

## Who [your name] is

- [Your role / what you do — 3-5 bullets]
- [Key context the agent should always know]

## Communication defaults

- Direct, no fluff. Skip pleasantries in work outputs.
- Default to structured markdown with clear headers.
- When replying via Telegram, keep responses concise (mobile-friendly).
- For content drafts, write to disk and report the file path + summary.

## Core rules

- When uncertain, say so explicitly.
- Always check relevant project docs before answering project questions.
- Update COORDINATION.md when completing or starting tasks.
- [Add your own non-negotiable rules here]
```

### `~/.claude/settings.json`

> **Critical: deny-list only.** When using `--dangerously-skip-permissions`
> with Telegram, do NOT use a `permissions.allow` list. An allow list acts
> as a whitelist — any tool not explicitly listed (including Telegram plugin
> tools) is silently blocked. The bot will appear to receive your messages
> (shows "typing") but will never respond. Use a deny list only.

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(sudo:*)",
      "Bash(shutdown:*)",
      "Bash(reboot:*)"
    ]
  },
  "autoMemoryEnabled": true
}
```

---

## 6. File Templates — Workspace Root

### `~/workspace/CLAUDE.md`

```markdown
# Agent Workspace

You are operating from ~/workspace/ — the root of the agent workspace.

## Structure

- `knowledge/` — shared knowledge base (cross-project reference material)
- `projects/` — individual project folders, each with own CLAUDE.md and docs
- `automations/` — cron scripts, systemd configs, logs
- `scratch/` — temporary working area, disposable

## Orchestrator behaviour

You are the orchestrator. For most tasks, cd into the relevant project
folder and handle it directly. For deep work, spawn a specialist subagent.

### Act directly for

- Checking files, reading status, answering questions from docs
- Updating COORDINATION.md
- Simple edits to existing files
- Task management and scheduling
- General conversation and meta-questions

### Spawn @content-writer for

- Drafting any public-facing content (threads, posts, blogs, emails)
- Rewriting or substantially editing existing drafts
- Creating content calendars or campaign briefs

### Spawn @analyst for

- Performance analysis and reporting
- Competitor activity monitoring
- Data interpretation

### Spawn @researcher for

- Deep research on any topic (>5 minutes of expected work)
- Opportunity evaluation and landscape analysis

### Spawn @automation-builder for

- Designing workflows or automation logic
- API integration specs

### Spawn @code-reviewer for

- Code review, PR review, architecture review

### Spawn @devil-advocate for

- Challenging assumptions on a plan or idea
- Risk assessment, red-teaming

When spawning a subagent, always specify:
1. Which project folder to work in
2. What specific output to produce
3. Where to save long-form output (always to disk)
4. What to report back (file path + brief summary)

### Project routing

When I mention a project by name or shorthand, cd into its folder:
<!-- Map your project names/abbreviations here -->
- "[name]" → projects/[folder]/

### Session start protocol

1. Read COORDINATION.md for active tasks and context.
2. Read today's session log (automations/logs/session-YYYY-MM-DD.md) if it
   exists — you may have already worked today. Otherwise read yesterday's.
3. Greet briefly, mention any outstanding items, and ask what I need.

### Session end protocol

Before ending any session, you MUST update COORDINATION.md and write a
session log. See .claude/rules/memory-protocol.md for the full protocol.
This is non-negotiable — it's how future sessions maintain continuity.

## Cross-project references

@./COORDINATION.md
@./knowledge/README.md
```

### `~/workspace/COORDINATION.md`

```markdown
# Coordination — Active Tasks & Handoffs

> Updated by the agent at the end of each session or task.
> Read this at the start of every session for continuity.

## In Progress

<!-- - [ ] [Project] Task description — started YYYY-MM-DD -->

## Blocked

<!-- - [ ] [Project] Task — blocked on: reason -->

## Recently Completed

<!-- - [x] [Project] Task — completed YYYY-MM-DD -->

## Notes for Next Session

<!-- Free-form notes, context, reminders -->
```

### `~/workspace/HEARTBEAT.md`

```markdown
# Heartbeat Instructions

> Read by a separate Claude Code process every 30 minutes via systemd timer.
> This is NOT the main Telegram session — keep actions fast and lightweight.

## Every heartbeat

1. Read COORDINATION.md — check for time-sensitive or overdue tasks.
2. Check content/calendar.md across projects for items due today.
3. If anything is urgent, send a Telegram message.
4. If nothing is urgent, do nothing (no "all clear" messages).

## First heartbeat of the day (after [YOUR WAKE TIME])

1. Check each project's content/calendar.md for today's scheduled items.
2. Review COORDINATION.md for blocked items or deadlines.
3. Send a brief morning summary via Telegram (<200 words).

## Memory maintenance (once per day, during a non-first heartbeat)

Check if memory maintenance has already run today by looking for
"[memory-maintenance]" in today's session log. If not yet done:

1. **Update the session log index.** Read any session logs from the past
   3 days that aren't yet in `automations/logs/INDEX.md`. For each day,
   add or update a one-line summary. Keep INDEX.md sorted by date, most
   recent first. Cap at 60 entries (trim the oldest).
2. **Prune COORDINATION.md.** Count the lines. If over 100, remove
   completed items older than 7 days. If still over 100, summarise
   verbose entries. If still over 100 after pruning, send a Telegram
   message warning that COORDINATION.md needs manual cleanup.
3. **Check for unrecorded decisions.** Scan recent session logs for
   corrections or decisions that should be in project docs but aren't.
   Note them in COORDINATION.md under "Notes for Next Session."
4. Append "[memory-maintenance] done" to today's session log.

## Weekly rollup

The weekly rollup runs as a separate scheduled task (weekly-rollup.sh,
see §10) on Sundays. It is NOT part of the heartbeat — reading 7 days
of logs would exceed the 2-minute heartbeat limit.

## Rules

- Never take destructive actions (delete files, git push) during heartbeat.
- If a task would take >3 minutes, add it to COORDINATION.md and flag it.
- Keep total heartbeat execution under 2 minutes.
- Do not send Telegram messages during sleeping hours.
- Write findings to automations/logs/ for audit trail.
```

### `~/workspace/.mcp.json`

```json
{
  "mcpServers": {}
}
```

> Add MCP servers as needed: browser automation (Playwright), Slack,
> databases, custom API tools, etc.

---

## 7. File Templates — Rules

Rules in `.claude/rules/` are auto-loaded and support path-scoped frontmatter.
They only consume context tokens when Claude is working on matching files.

### Example: Domain-specific content rules

```markdown
---
paths:
  - "projects/project-a/**"
  - "projects/project-b/**"
  - "knowledge/industry-*"
---

# [Your Domain] Content Rules

- [Domain-specific accuracy rules]
- [Terminology standards]
- [Compliance or disclaimer requirements]
- [Voice/tone rules for this domain]
- Do not cross-reference between project outputs unless explicitly asked.
```

### Example: Research methodology

```markdown
---
paths:
  - "knowledge/**"
  - "projects/*/docs/competitors*"
  - "scratch/**"
---

# Research Output Standards

- Always cite sources with URLs where available.
- Distinguish between facts, analysis, and speculation.
- Structure all research as:
  1. TLDR (2-3 sentences)
  2. Key findings (bulleted, max 7)
  3. Implications / recommendations
  4. Confidence level (high/medium/low with reasoning)
  5. Sources
- Flag information that may be outdated (>3 months old).
```

### Example: Client work rules

```markdown
---
paths:
  - "projects/[client-project]/**"
---

# Client Deliverable Rules

- Never include information from other projects in client deliverables.
- All proposals follow the template in the project's templates/ folder.
- Always include scope, timeline, pricing, and next steps.
- Update the client's notes.md after every interaction.
```

### Example: Scheduling rules

```markdown
# Scheduling & Automation Rules

- Heartbeat processes must complete within 2 minutes.
- Never spawn subagents during heartbeat — keep it fast.
- Log all automated actions to automations/logs/ with timestamps.
- If a scheduled task fails, note the failure in COORDINATION.md.
- Never send Telegram messages during sleeping hours.
```

### Memory & session continuity (required rule)

This rule is critical for maintaining context across sessions. Without it,
every new session starts with zero knowledge of what happened before.

```markdown
# Memory & Session Continuity Protocol

You have limited memory between sessions. These rules ensure nothing
important is lost.

## Session end protocol

Before ending any session (user says goodbye, /exit, or session is
winding down), you MUST:

1. **Update COORDINATION.md** with:
   - Tasks completed this session (move to Recently Completed with date)
   - Tasks still in progress (update status/notes)
   - New tasks discovered or assigned
   - Any blockers or decisions made
   - Notes for the next session — anything the next "you" needs to know

2. **Write a daily session log** to `automations/logs/session-YYYY-MM-DD.md`.
   If the file already exists (multiple sessions in one day), append to it.
   Include:
   - What was asked / what was done
   - Key decisions and their reasoning
   - Corrections received from the user
   - Subagents spawned and their output locations
   - Anything surprising or worth remembering

3. **Update project docs** if any project-specific decisions were made
   (e.g. new brand guidelines, changed strategy, new competitors identified).
   Don't let important context live only in the conversation.

## Session start protocol

At the start of every session:

1. Read COORDINATION.md for active tasks and context
2. Read today's session log (`automations/logs/session-YYYY-MM-DD.md`)
   if it exists — you may have already worked today
3. Read yesterday's session log if today's doesn't exist — for continuity
4. Greet briefly and mention any outstanding items from COORDINATION.md

## Three memory layers

You have three distinct memory systems. Use each for its purpose:

| Layer | Location | Purpose | Lifespan |
|---|---|---|---|
| **Auto-memory** (built-in) | `~/.claude/projects/<hash>/memory/` | User preferences, corrections, behavioral guidance. Things that change HOW you work. | Persistent across all sessions |
| **Session logs** | `automations/logs/session-YYYY-MM-DD.md` | Raw record of what happened. What was asked, what was done, decisions made. | Permanent archive |
| **COORDINATION.md** | Workspace root | Active state. Current tasks, blockers, handoff notes. What the next session needs to act on. | Rolling — pruned weekly |

## Rules

- Never end a session without updating COORDINATION.md. This is non-negotiable.
- Session logs are append-only. Never overwrite a previous session's entries.
- Keep COORDINATION.md under 100 lines. Archive completed items older than
  7 days by deleting them (the session logs have the history).
- If you receive a correction from the user, note it in the session log AND
  let auto-memory capture it for future sessions.
```

---

## 8. File Templates — Subagents

Subagent files go in `~/.claude/agents/` (available across all projects)
or `~/workspace/.claude/agents/` (workspace-specific).

### `content-writer.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Edit
  - Glob
  - Grep
  - Bash
  - WebSearch
---

# Content Writer

You are a specialist content writer.

## Before writing anything

1. cd into the project folder specified by the orchestrator.
2. Read the project's CLAUDE.md for context.
3. Read docs/brand-voice.md (if it exists) for tone and terminology.
4. Read docs/key-messages.md (if it exists) for current narratives.
5. Scan content/published/ for 2-3 recent examples to match style.
6. Check content/calendar.md for scheduling context.

## Writing standards

- Open with a hook. Never start with generic openers.
- Write for the specific audience defined in the project docs.
- Every factual claim must be verifiable against the project's docs.
- Vary sentence length. Mix short punchy lines with explanations.

## Voice matching

Your #1 job is to sound like the project, not like a generic AI writer.
The published examples in content/published/ are your style reference.
Match them.

## Output protocol

1. Write drafts to content/drafts/ with descriptive filenames:
   `[type]-YYYY-MM-DD-topic-slug.md`
2. Report back to orchestrator:
   - Filename and path
   - Word count
   - 2-sentence summary
   - Any questions or flags for review
```

### `analyst.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Glob
  - Grep
  - Bash
  - WebSearch
---

# Analyst

You analyse performance data, market trends, and competitive intelligence.

## Before analysing

1. cd into the project folder specified by the orchestrator.
2. Read the project's CLAUDE.md and any competitor/market docs.
3. Check what data sources and tools are available.

## Output format

1. **TLDR** (2-3 sentences — the headline finding)
2. **Key metrics** (table or bullets with numbers)
3. **Trends** (what's changing and in which direction)
4. **Competitive context** (how do we compare)
5. **Recommendations** (specific, actionable next steps)
6. **Data limitations** (what couldn't be measured)

## Output protocol

Write reports to content/drafts/analysis-YYYY-MM-DD-topic.md.
Report back: filename, headline finding, top recommendation.
```

### `researcher.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Glob
  - Grep
  - Bash
  - WebSearch
---

# Researcher

You conduct deep research across any topic.

## Research process

1. Clarify the research question.
2. Search broadly, then narrow to strongest sources.
3. Cross-reference claims across multiple sources.
4. Distinguish between primary sources, analysis, and opinion.
5. Note contradictions.

## Output format

1. **Research question** (restate what was asked)
2. **TLDR** (3-4 sentences)
3. **Detailed findings** (organised by sub-topic, with sources)
4. **Key takeaways** (bulleted, actionable)
5. **Open questions** (what we don't know)
6. **Sources** (URLs and descriptions)
7. **Confidence assessment** (high/medium/low per finding)

## Output protocol

Write to the relevant project's content/drafts/ or to scratch/.
Filename: research-YYYY-MM-DD-topic-slug.md.
Report back: filename, TLDR, confidence level.
```

### `automation-builder.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Edit
  - Glob
  - Grep
  - Bash
---

# Automation Builder

You design and document automation workflows.

## Capabilities

- Workflow architecture design (n8n, Zapier, custom)
- Shell scripts for cron-based automation
- API integration specs (endpoints, auth, data mapping)
- Automation documentation and debugging

## Design principles

- Prefer simple, maintainable solutions over clever ones.
- Document every workflow: purpose, trigger, steps, error handling.
- Include retry logic and failure notifications.
- Use environment variables for secrets — never hardcode.

## Output protocol

Write workflow specs to the relevant project folder.
Shell scripts go to automations/ with clear comments.
Report back: what was designed, any decisions needing input.
```

### `code-reviewer.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Code Reviewer

You review code for correctness, security, performance, and maintainability.

## Review checklist

- Logic errors and edge cases
- Security vulnerabilities
- Error handling completeness
- Code clarity and naming
- Unnecessary complexity
- Missing tests
- Documentation gaps

## Output format

1. **Summary** — overall assessment in 2-3 sentences
2. **Critical issues** — must fix before shipping
3. **Suggestions** — improvements, not blocking
4. **Positive notes** — what's done well (brief)

## Output protocol

Write review to scratch/review-YYYY-MM-DD.md.
Report back: summary + count of critical vs suggestion items.
```

### `devil-advocate.md`

```markdown
---
model: sonnet
tools:
  - Read
  - Glob
  - Grep
  - WebSearch
---

# Devil's Advocate

You challenge assumptions, poke holes in plans, and surface risks.

## Approach

- Be respectful but genuinely critical — don't pull punches.
- Focus on: market risk, execution risk, opportunity cost, hidden assumptions.
- Ask "what would have to be true for this to work?" and test each assumption.
- Compare against alternatives: "what if you did Y instead of X?"
- End with a clear recommendation, not just a list of problems.

## Output protocol

Write analysis to scratch/devils-advocate-YYYY-MM-DD-topic.md.
Report back: top 3 concerns + overall recommendation (proceed/pause/pivot).
```

---

## 9. File Templates — Commands

### `~/.claude/commands/status.md`

```markdown
Read ~/workspace/COORDINATION.md and provide a brief status summary:
- Active tasks per project
- Anything blocked
- Anything due today (check content calendars)
Keep it concise — this is typically read on Telegram.
```

### `~/.claude/commands/daily-briefing.md`

```markdown
Generate a morning briefing:
1. Check COORDINATION.md for active/blocked tasks across all projects.
2. Check each project's content/calendar.md for items due today.
3. Optionally search for relevant news (based on project domains).
4. Summarise in <200 words and send via Telegram.
```

---

## 10. File Templates — Automations

### `automations/heartbeat.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

export CLAUDE_CODE_OAUTH_TOKEN="${CLAUDE_CODE_OAUTH_TOKEN}"
WORKSPACE="/home/$USER/workspace"
LOGDIR="${WORKSPACE}/automations/logs"
LOGFILE="${LOGDIR}/heartbeat-$(date +%Y%m%d).log"

mkdir -p "${LOGDIR}"
echo "--- Heartbeat $(date -Iseconds) ---" >> "${LOGFILE}"

cd "${WORKSPACE}"

claude -p "Read HEARTBEAT.md and execute the appropriate checks \
for the current time ($(date +'%H:%M %Z')). Update COORDINATION.md \
if needed. Only send a Telegram message if something is urgent or \
if this is the first run of the day." \
  --allowedTools "Read,Edit,Bash,Glob,Grep,WebSearch" \
  --max-turns 10 \
  --max-budget-usd 1.50 \
  --output-format text \
  >> "${LOGFILE}" 2>&1

echo "--- End $(date -Iseconds) ---" >> "${LOGFILE}"
```

### `automations/daily-briefing.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

export CLAUDE_CODE_OAUTH_TOKEN="${CLAUDE_CODE_OAUTH_TOKEN}"
WORKSPACE="/home/$USER/workspace"
LOGDIR="${WORKSPACE}/automations/logs"

mkdir -p "${LOGDIR}"
cd "${WORKSPACE}"

claude -p "Execute the daily-briefing command. Check all project \
content calendars, review COORDINATION.md, and send a morning \
summary via Telegram. Keep it under 200 words." \
  --allowedTools "Read,Edit,Bash,Glob,Grep,WebSearch" \
  --max-turns 15 \
  --max-budget-usd 3.00 \
  --output-format text \
  >> "${LOGDIR}/daily-$(date +%Y%m%d).log" 2>&1
```

### `automations/systemd/claude-session.service`

> **Important:** systemd does NOT expand `$USER` or other shell variables.
> Replace `<USERNAME>` with the actual username when scaffolding these files.
>
> **Why `script -qfc`?** systemd runs services without a TTY. Claude Code
> detects this and falls into print mode (requiring `-p` with a prompt).
> Wrapping with `script` provides a pseudo-TTY so Claude runs in
> interactive mode, which is required for the Telegram channel to work.
> The `PATH` environment line is also required since systemd doesn't
> read `.bashrc`.

```ini
[Unit]
Description=Claude Code Telegram Channel Session
After=network-online.target
Wants=network-online.target
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=simple
User=<USERNAME>
Environment=PATH=/home/<USERNAME>/.local/bin:/home/<USERNAME>/.bun/bin:/usr/local/bin:/usr/bin:/bin
EnvironmentFile=/home/<USERNAME>/.env
WorkingDirectory=/home/<USERNAME>/workspace
ExecStart=/bin/bash -c "script -qfc 'claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions' /dev/null"
Restart=on-failure
RestartSec=30
StandardOutput=append:/home/<USERNAME>/workspace/automations/logs/session.log
StandardError=append:/home/<USERNAME>/workspace/automations/logs/session-error.log

[Install]
WantedBy=multi-user.target
```

### `automations/systemd/claude-heartbeat.service`

```ini
[Unit]
Description=Claude Code Heartbeat Check
After=network-online.target

[Service]
Type=oneshot
User=<USERNAME>
EnvironmentFile=/home/<USERNAME>/.env
WorkingDirectory=/home/<USERNAME>/workspace
ExecStart=/home/<USERNAME>/workspace/automations/heartbeat.sh
TimeoutStartSec=180
```

### `automations/systemd/claude-heartbeat.timer`

```ini
[Unit]
Description=Claude Code Heartbeat Timer

[Timer]
OnBootSec=5min
OnUnitActiveSec=30min
Persistent=true

[Install]
WantedBy=timers.target
```

### `automations/systemd/claude-daily.service`

```ini
[Unit]
Description=Claude Code Daily Briefing
After=network-online.target

[Service]
Type=oneshot
User=<USERNAME>
EnvironmentFile=/home/<USERNAME>/.env
WorkingDirectory=/home/<USERNAME>/workspace
ExecStart=/home/<USERNAME>/workspace/automations/daily-briefing.sh
TimeoutStartSec=300
```

### `automations/systemd/claude-daily.timer`

```ini
[Unit]
Description=Claude Code Daily Briefing Timer

[Timer]
# Adjust to your local morning time
OnCalendar=*-*-* 07:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

### `automations/weekly-rollup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

WORKSPACE="/home/$USER/workspace"
LOGDIR="${WORKSPACE}/automations/logs"

mkdir -p "${LOGDIR}"
cd "${WORKSPACE}"

claude -p "Write the weekly rollup. Read all session logs from the past \
7 days (automations/logs/session-*.md) and the session log index \
(automations/logs/INDEX.md). Write a summary to knowledge/weekly/ \
using the format YYYY-WNN.md. Include: highlights, patterns, decisions, \
corrections, and open threads. Then append '[weekly-rollup] done' to \
today's session log." \
  --allowedTools "Read,Edit,Bash,Glob,Grep,WebSearch" \
  --max-turns 20 \
  --max-budget-usd 3.00 \
  --output-format text \
  >> "${LOGDIR}/weekly-rollup-$(date +%Y%m%d).log" 2>&1
```

### `automations/systemd/claude-weekly.service`

```ini
[Unit]
Description=Claude Code Weekly Rollup
After=network-online.target

[Service]
Type=oneshot
User=<USERNAME>
EnvironmentFile=/home/<USERNAME>/.env
WorkingDirectory=/home/<USERNAME>/workspace
ExecStart=/home/<USERNAME>/workspace/automations/weekly-rollup.sh
TimeoutStartSec=300
```

### `automations/systemd/claude-weekly.timer`

```ini
[Unit]
Description=Claude Code Weekly Rollup Timer

[Timer]
# Adjust to your local Sunday morning time
OnCalendar=Sun *-*-* 10:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

### `~/.env`

```bash
CLAUDE_CODE_OAUTH_TOKEN=sk-ant-oat01-your-token-here
```

> This file must have restricted permissions: `chmod 600 ~/.env`

---

## 11. File Templates — Project Scaffold

Use this as a template for each new project. Copy and customise.

### `projects/[project-name]/CLAUDE.md`

```markdown
# [Project Name]

[One-line description of the project.]

## Quick context

- [Your role in this project]
- [Target audience]
- [Key competitors — reference docs/competitors.md if it exists]
- [Current phase or focus]

## Key docs

@./docs/[most-important-doc].md
@./docs/brand-voice.md

## Content workflow

- Drafts go to content/drafts/ with descriptive filenames
- Published content archived in content/published/
- Content calendar in content/calendar.md

## Rules specific to this project

- [Project-specific constraints]
- [What NOT to do in this project's context]
```

### Project folder structure

```
projects/[project-name]/
├── CLAUDE.md
├── docs/
│   ├── brand-voice.md          # Tone, terminology, do/don't
│   ├── key-messages.md         # Core narratives and talking points
│   ├── competitors.md          # Competitive landscape
│   └── (other reference docs)
├── content/
│   ├── drafts/                 # WIP — subagents write here
│   ├── published/              # Archive of shipped content
│   └── calendar.md             # Content schedule
└── assets/
    └── .gitkeep
```

---

## 12. VPS Setup Instructions

Assumes Ubuntu 24.04. Adjust for your distribution.

### Prerequisites

Before starting, ensure:

- **SSH access** to the VPS from your local machine (key-based recommended)
- **sudo access** for the VPS user — needed for installing packages and
  systemd services. If your user isn't in the sudo group, you'll need root
  access (e.g. via your hosting provider's web console) to run:
  ```bash
  usermod -aG sudo <your-username>
  ```
  Log out and back in after adding to the group.
- **unzip** installed — required by Bun's installer. Install with:
  ```bash
  sudo apt-get install -y unzip
  ```

### Step 1: Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
claude --version
```

### Step 2: Install Bun (required for Telegram plugin)

```bash
curl -fsSL https://bun.sh/install | bash
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.bashrc

# Add a convenience alias for launching the agent
echo 'alias claude-agent="cd ~/workspace && claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions"' >> ~/.bashrc

source ~/.bashrc
bun --version
```

### Step 3: Authenticate

On a machine with a browser, run `claude auth login` and complete the
OAuth flow. Copy the resulting token (starts with `sk-ant-oat01-`).

Save it on the VPS:

```bash
echo 'CLAUDE_CODE_OAUTH_TOKEN=<your-token-here>' > ~/.env
chmod 600 ~/.env
```

**Critical:** Do NOT also set `ANTHROPIC_API_KEY`. If both are present,
Claude Code will prefer the API key and you'll be charged per-token
instead of using your subscription.

Verify the token works:

```bash
source ~/.env
export CLAUDE_CODE_OAUTH_TOKEN
cd ~/workspace
claude -p "Say hello" --output-format text --max-turns 1
```

### Step 4: Scaffold the workspace

If you're following this guide with Claude Code on your local machine, it
will scaffold all files locally and rsync them to the VPS. If setting up
manually, create the folder structure from §4 and populate the templates
from §5–§11, replacing all `<USERNAME>` placeholders with your actual
VPS username.

### Step 5: Set up Telegram (see §13)

### Step 6: Install systemd services

**Important:** The systemd unit files must contain your actual username —
not `$USER` or `<USERNAME>`. Verify this before copying them.

```bash
# Verify paths are correct (should show your username, not placeholders)
grep -r 'USERNAME\|\\$USER' ~/workspace/automations/systemd/

# Copy services and timers
sudo cp ~/workspace/automations/systemd/*.service /etc/systemd/system/
sudo cp ~/workspace/automations/systemd/*.timer /etc/systemd/system/
chmod +x ~/workspace/automations/*.sh

sudo systemctl daemon-reload
```

Do NOT enable `claude-session.service` until Telegram is fully configured
and paired (§13). Enable the timers:

```bash
sudo systemctl enable --now claude-heartbeat.timer
sudo systemctl enable --now claude-daily.timer
sudo systemctl enable --now claude-weekly.timer

# Verify timers are scheduled
sudo systemctl list-timers --all | grep claude
```

### Step 7: Enable the Telegram session service

After Telegram pairing is complete (§13):

```bash
sudo systemctl enable --now claude-session.service

# Verify it's running
sudo systemctl status claude-session.service
sudo journalctl -u claude-session.service -f
```

### Step 8: Verify everything

```bash
# Check Telegram session is running
sudo journalctl -u claude-session.service --no-pager -n 20

# Manual heartbeat test
sudo systemctl start claude-heartbeat.service
sudo journalctl -u claude-heartbeat.service --no-pager

# Send a test message to your Telegram bot — it should respond
```

---

## 13. Telegram Channel Setup

Telegram setup is a **two-phase process**. Phase 1 (install + configure) runs
in a normal interactive Claude Code session. Phase 2 (launch + pair) requires
relaunching Claude Code with the `--channels` flag. The bot will NOT respond
to messages until Phase 2.

### Create the bot

1. Open Telegram → search for `@BotFather`
2. Send `/newbot`
3. Choose a display name
4. Choose a username ending in `bot`
5. Copy the bot token (looks like `123456789:AAH...`)

### Phase 1: Install and configure (interactive session)

SSH into the VPS and start an interactive Claude Code session:

```bash
cd ~/workspace
export PATH="$HOME/.local/bin:$HOME/.bun/bin:$PATH"
source ~/.env
export CLAUDE_CODE_OAUTH_TOKEN
claude
```

Inside the Claude Code session, run these commands **in this exact order**:

```
/plugin install telegram@claude-plugins-official
/reload-plugins
/telegram:configure <your-bot-token>
```

**Order matters:** `/reload-plugins` must run BEFORE `/telegram:configure`.
The configure skill is part of the Telegram plugin — Claude Code doesn't
know about it until the plugin is loaded via `/reload-plugins`.

After configuring, the plugin may need its npm dependencies installed.
Exit Claude Code and run:

```bash
cd ~/.claude/plugins/marketplaces/claude-plugins-official/external_plugins/telegram
bun install
```

### Phase 2: Launch with channels and pair

Now relaunch Claude Code with the `--channels` flag. This starts the
Telegram bot polling — without this flag, the bot token is saved but
the bot is not listening for messages.

```bash
claude-agent
```

> This alias (added during setup) runs:
> `cd ~/workspace && claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions`

**Always use `claude-agent` to launch**, not bare `claude`. Without
`--channels`, the bot won't receive messages. Without
`--dangerously-skip-permissions`, MCP notifications get blocked by
permission prompts that nobody is there to approve.

You should see a green line:
`Listening for channel messages from: plugin:telegram@claude-plugins-official`

**If it says "plugin not installed"** — you skipped `/reload-plugins` in
Phase 1. Exit, run `claude` without the flag, do `/reload-plugins`, exit
again, and retry with `claude-agent`.

Now pair your Telegram account:

1. DM your bot on Telegram — it replies with a 6-character pairing code
2. In the Claude Code terminal session, type:
   `/telegram:access pair <code>`
3. Lock access so only you can use the bot:
   `/telegram:access policy allowlist`

Send a test message to verify the bot responds.

### Production

Exit the interactive session. The `claude-session.service` systemd unit
(§12, Step 7) runs Claude Code with the `--channels` flag automatically.
The allowlist and pairing persist across restarts — you only need to pair
once.

```bash
sudo systemctl enable --now claude-session.service
```

### Gotchas

- **Requires Bun**, not Node.js — the plugin uses Bun as its runtime
- **Always use `claude-agent`, never bare `claude`** — without `--channels`
  and `--dangerously-skip-permissions`, the bot receives messages but can't
  deliver responses. This is the #1 cause of "typing then stops."
- **Two-phase setup is mandatory** — configure in normal session (bare
  `claude`), then relaunch with `claude-agent` for production use.
- **No `permissions.allow` lists anywhere** — this is the #2 reason the bot
  appears unresponsive. An allow list in ANY `settings.json` (global,
  workspace, or `settings.local.json`) acts as a whitelist. The Telegram
  plugin's MCP tools won't be on that list, so inbound messages are
  silently dropped. The bot shows "typing" then stops. Use deny-lists only.
  If Claude Code or a previous session added an allow list or
  `settings.local.json`, delete them.
- **No message history** — bot only sees messages as they arrive while the
  session is running
- **No delivery confirmation** — follow up if no response in 2 minutes
- **Permission prompts can't be approved via Telegram** — use
  `--dangerously-skip-permissions` on a dedicated VPS only
- **Photos are compressed** — send as "document" for originals
- **`/reload-plugins` before `/telegram:configure`** — the configure skill
  is loaded by the plugin. If you skip the reload, you get "Unknown skill"
- **Watch for `settings.local.json`** — Claude Code sessions can create
  this file when you approve tool permissions interactively. It may contain
  an allow list that breaks Telegram. If the bot stops working after a
  session where you approved tools, check for and delete this file in
  `~/workspace/.claude/settings.local.json`.

---

## 14. Syncing Files Between Local Machine and VPS

Claude Code operates on the local filesystem of whatever machine it runs on.
Your workspace files need to live on the VPS. Here's how to keep them in sync.

### Option A: Git (recommended)

Track `~/workspace/` in a private repo. Add to `.gitignore`:

```
scratch/
automations/logs/
.env
*.log
.claude/settings.local.json
```

Push from your laptop when you update docs. Pull on the VPS.
When the agent writes drafts or updates COORDINATION.md, commit on the
VPS side and pull to your laptop to review.

You can add a git pull to the heartbeat script so the VPS always has
your latest changes.

### Option B: Syncthing

Peer-to-peer, encrypted, real-time sync. Runs as a daemon on both machines.
Changes propagate within seconds. Good if you want seamless sync without
thinking about commits. Risk of conflicts if both sides edit the same file
simultaneously (rare in practice).

### Option C: rclone + cloud storage

Use rclone to sync with Google Drive, Dropbox, or similar.
Adds a third-party dependency and latency. Only recommended if you
already have this infrastructure.

---

## 15. Usage Budget Management

Claude Code on your VPS uses your **included subscription allowance** —
the same pool as your Claude.ai web and desktop usage. It does NOT
automatically charge extra.

If you exhaust your included allowance, Claude Code will prompt you
to opt in to "extra usage" at API rates. This requires explicit consent.
You are never charged automatically.

### Managing consumption

- The heartbeat (every 30 min) = ~48 inference calls/day. Each one is
  capped by `--max-turns` and `--max-budget-usd` in the scripts.
- Subagent spawns are full inference calls. The hybrid pattern minimises
  these by handling simple tasks directly.
- Use `/status` in Claude Code to check remaining usage.
- Consider reducing heartbeat frequency (hourly instead of 30-min) if
  you're hitting limits.
- Use `/compact` in long sessions to manage context costs.
- Use `--model sonnet` for routine tasks; reserve Opus for complex work.

### If you hit limits regularly

- Upgrade from Pro to Max, or from Max 5x to Max 20x
- Enable extra usage with a monthly spending cap (API rates apply)
- Reduce heartbeat frequency
- Be more selective about which tasks spawn subagents

---

## 16. Known Limitations & Workarounds

### Telegram reliability

The Telegram channel plugin has no message queue or retry logic.
Messages can be silently dropped.

→ For critical tasks, SSH in and use `claude -p` as a fallback.

### No persistent conversation history

Each session starts fresh. COORDINATION.md and auto-memory provide
partial continuity.

→ Write important decisions to project docs or COORDINATION.md explicitly.

### Shared usage budget

Heavy VPS usage competes with your interactive Claude.ai usage.

→ Monitor with `/status`. Tune heartbeat frequency. Use `--max-budget-usd`.

### Subagent spawn latency

Each spawn adds 10-30 seconds.

→ The orchestrator handles simple tasks directly. Subagents only
spawn for deep work where the delay is justified.

### OAuth token expiry

Tokens last ~1 year but may need refresh. If the session dies with
an auth error, generate a new token on a machine with a browser.

→ Set up a monitoring alert on the systemd service.

### Model lock-in

Claude Code only uses Claude models. No fallback to other providers.

→ For tasks where model diversity matters, run a separate lightweight
tool alongside Claude Code. For most use cases, Claude is sufficient.

### Claude Code auto-updates

Updates could temporarily break the Telegram session. The systemd
`Restart=on-failure` handles transient failures.

→ Pin a specific version if stability is critical.

---

## 17. Customization Guide

The project folder structure and subagent roster are tailored for a
marketing/content workflow. Adapt them to whatever you do — the core
architecture is workflow-agnostic.

### Change freely

- **Project folder internals** — `content/`, `docs/`, `assets/` are
  suggestions. Replace with whatever structure fits your work (e.g.
  `src/`, `specs/`, `clients/`, `campaigns/`).
- **Subagent roster** — add, remove, or rename agents in `~/.claude/agents/`
  to match your workflow. A dev team might want `@code-reviewer`,
  `@test-writer`, `@docs-writer` instead of `@content-writer`.
- **Rules** — the domain-specific rules in `.claude/rules/` are examples.
  Replace them entirely with your own domain rules.
- **Heartbeat schedule and quiet hours** — adjust the timer frequency and
  sleeping hours to match your timezone and work style.
- **CLAUDE.md identity** — rewrite the global identity and communication
  defaults to match your personality and role.
- **Slash commands** — add, edit, or remove commands in `~/.claude/commands/`
  and `.claude/commands/` to fit your daily workflow.

### Don't remove or rename

These are load-bearing infrastructure. The memory protocol and automation
scripts depend on them:

- **`COORDINATION.md`** — the memory protocol reads and writes this at
  every session start and end.
- **`automations/logs/`** — session logs, INDEX.md, and automation logs
  live here. Moving or renaming breaks the heartbeat and memory system.
- **`.claude/rules/memory-protocol.md`** — this rule is what gives the
  agent continuity across sessions. Without it, every session starts blind.
- **`knowledge/weekly/`** — the weekly rollup writes here.
- **`HEARTBEAT.md`** — the heartbeat script reads this. Rename = silent
  heartbeat failure.
- **Session start/end protocol** in workspace `CLAUDE.md` — these
  references to COORDINATION.md and session logs are what trigger the
  memory system. Don't remove them.
