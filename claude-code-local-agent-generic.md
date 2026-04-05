# Claude Code Agent — Local Setup Guide

> **The same orchestrator + subagent architecture as the VPS guide, but
> running on your own machine.** No server to manage, no SSH, no systemd.
> Trade-off: the agent only runs while your machine is awake.
>
> Feed this document to Claude Code and ask it to set up your workspace.
> Then populate the knowledge base with your own project context.

---

## Instructions for Claude Code

**You are reading this because a user asked you to set up their local agent
workspace. Follow this protocol exactly.**

### What to gather first

Before scaffolding anything, ask the user for:

1. **Their name** (used in the global CLAUDE.md identity file)
2. **Their timezone and location** (for heartbeat quiet hours and daily timer)
3. **What they do** (3-5 bullet role description for the identity file)
4. **Telegram bot token** — or whether they still need to create one via
   @BotFather. Telegram is optional for local use — the user can also just
   interact via the terminal.
5. **Project names** — even placeholders are fine; they can be fleshed out
   later
6. **Their OS** — macOS or Linux. This determines how background automation
   (heartbeat, daily briefing) is set up.

### Setup sequence

1. **Check prerequisites** — Claude Code and Bun must be installed.
2. **Scaffold the workspace** — create all files directly in `~/workspace/`
   and `~/.claude/`. Replace ALL placeholders in every template with the
   user's actual values before writing files.
3. **Configure Telegram** (if desired) — two-phase process, see §13.
4. **Set up automation** (if desired) — launchd on macOS, cron on Linux.
5. **Verify** — test a quick `claude -p` call from the workspace.

### When to prompt the user

Only ask the user to take action when:
- A command requires their password (e.g. loading launchd agents)
- Interactive input is needed (Telegram pairing)
- A decision needs their input (project names, preferences)

For everything else, do it yourself.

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
12. [Local Setup Instructions](#12-local-setup-instructions)
13. [Telegram Channel Setup (Optional)](#13-telegram-channel-setup-optional)
14. [Usage Budget Management](#14-usage-budget-management)
15. [Known Limitations & Workarounds](#15-known-limitations--workarounds)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│              YOU (Terminal or Telegram)                      │
└─────────────────────┬───────────────────────────────────────┘
                      │ Direct input or Telegram Channel plugin
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 ORCHESTRATOR AGENT                           │
│           (~/workspace/ — interactive session)               │
│                                                             │
│  • Receives messages (terminal or Telegram)                 │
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
  │  launchd/cron → claude -p every 30 min      │
  │  Reads HEARTBEAT.md, takes proactive action  │
  │  Independent of the main session             │
  └─────────────────────────────────────────────┘
```

**Key design decisions:**

1. **The orchestrator handles most tasks directly.** It cds into project
   folders to read files, check status, make quick edits. No extra inference
   calls for simple questions.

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
   the file path and a brief summary. This avoids compression loss when
   results pass back to the parent context.

5. **COORDINATION.md is the short-term memory.** Claude Code doesn't persist
   full conversation history across sessions. This file tracks active tasks,
   handoffs, and notes — read at the start of every session.

6. **HEARTBEAT.md drives proactive behaviour.** A scheduled process runs a
   one-shot `claude -p` call periodically. It reads this file and takes
   autonomous action (checking deadlines, monitoring, alerting). Independent
   of the main session. Only runs while your machine is awake.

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
4. **Report back concisely** — orchestrator relays summary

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
# WORKSPACE — your agent's working directory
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
│   │   └── (same structure)
│   │
│   └── project-c/                         # ── Add as many as you need ──
│       └── (same structure)
│
├── automations/
│   ├── README.md                          # How the automation layer works
│   ├── heartbeat.sh                       # 30-min heartbeat script
│   ├── daily-briefing.sh                  # Morning briefing script
│   ├── weekly-rollup.sh                   # Sunday weekly summary script
│   ├── logs/                              # Automation logs
│   │   ├── INDEX.md                       # One-line-per-day searchable index
│   │   └── .gitkeep
│   └── launchd/                           # macOS launchd plist files
│       ├── com.claude.heartbeat.plist     # 30-min heartbeat
│       ├── com.claude.daily.plist         # Morning briefing
│       └── com.claude.weekly.plist        # Sunday weekly rollup
│
└── scratch/                               # Temporary working space
    └── .gitkeep
```

---

## 5. File Templates — Global Config

### `~/.claude/CLAUDE.md`

This is your **identity file** — loaded into every Claude Code session.
Keep it under 80 lines.

```markdown
# Identity

You are [your name]'s personal AI agent running locally.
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

**If you are NOT using Telegram**, you can use an allow list for tighter
control over what tools Claude can use without prompting:

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Edit",
      "Glob",
      "Grep",
      "Bash(cat:*)",
      "Bash(ls:*)",
      "Bash(find:*)",
      "Bash(head:*)",
      "Bash(tail:*)",
      "Bash(wc:*)",
      "Bash(date:*)",
      "Bash(echo:*)",
      "Bash(mkdir:*)",
      "Bash(cp:*)",
      "Bash(mv:*)",
      "Bash(git:*)"
    ],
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

**If you ARE using Telegram**, use a deny-list only. An allow list silently
blocks the Telegram plugin's MCP tools — the bot will show "typing" then
stop, with no error message. This also applies to `settings.json` in the
workspace `.claude/` directory and any `settings.local.json` files.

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
- `automations/` — scheduled scripts and logs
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
> Session logs with full detail: automations/logs/session-YYYY-MM-DD.md

## In Progress

<!-- - [ ] [Project] Task description — started YYYY-MM-DD -->

## Blocked

<!-- - [ ] [Project] Task — blocked on: reason -->

## Recently Completed

<!-- - [x] [Project] Task — completed YYYY-MM-DD -->
<!-- Archive items older than 7 days — session logs have the history -->

## Notes for Next Session

<!-- Free-form notes, context, reminders -->
<!-- The next "you" reads this first. Make it count. -->
```

### `~/workspace/HEARTBEAT.md`

```markdown
# Heartbeat Instructions

> Read by a separate Claude Code process on a schedule.
> This is NOT the main session — keep actions fast and lightweight.

## Every heartbeat

1. Read COORDINATION.md — check for time-sensitive or overdue tasks.
2. Check content/calendar.md across projects for items due today.
3. If anything is urgent, write a note to COORDINATION.md.
4. If nothing is urgent, do nothing.

## First heartbeat of the day (after [YOUR WAKE TIME])

1. Check each project's content/calendar.md for today's scheduled items.
2. Review COORDINATION.md for blocked items or deadlines.
3. Write a brief morning summary to scratch/daily-briefing-latest.md.

## Memory maintenance (once per day, during a non-first heartbeat)

Check if memory maintenance has already run today by looking for
"[memory-maintenance]" in today's session log. If not yet done:

1. **Update the session log index.** Read any session logs from the past
   3 days that aren't yet in `automations/logs/INDEX.md`. For each day,
   add or update a one-line summary. Keep INDEX.md sorted by date, most
   recent first. Cap at 60 entries (trim the oldest).
2. **Prune COORDINATION.md.** Count the lines. If over 100, remove
   completed items older than 7 days. If still over 100, summarise
   verbose entries. If still over 100 after pruning, write a warning
   to COORDINATION.md notes section.
3. **Check for unrecorded decisions.** Scan recent session logs for
   corrections or decisions that should be in project docs but aren't.
   Note them in COORDINATION.md under "Notes for Next Session."
4. Append "[memory-maintenance] done" to today's session log.

## Weekly rollup

The weekly rollup runs as a separate scheduled task (weekly-rollup.sh)
on Sundays. It is NOT part of the heartbeat — reading 7 days of logs
would exceed the 2-minute heartbeat limit.

## Rules

- Never take destructive actions (delete files, git push) during heartbeat.
- If a task would take >3 minutes, add it to COORDINATION.md and flag it.
- Keep total heartbeat execution under 2 minutes.
- Write findings to automations/logs/ for audit trail.
```

> **Note for Telegram users:** If you have Telegram configured, replace
> "write a note" with "send a Telegram message" in the heartbeat
> instructions above.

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
Keep it concise.
```

### `~/.claude/commands/daily-briefing.md`

```markdown
Generate a morning briefing:
1. Check COORDINATION.md for active/blocked tasks across all projects.
2. Check each project's content/calendar.md for items due today.
3. Optionally search for relevant news (based on project domains).
4. Summarise in <200 words.
```

---

## 10. File Templates — Automations

### `automations/heartbeat.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

WORKSPACE="$HOME/workspace"
LOGDIR="${WORKSPACE}/automations/logs"
LOGFILE="${LOGDIR}/heartbeat-$(date +%Y%m%d).log"

mkdir -p "${LOGDIR}"
echo "--- Heartbeat $(date -Iseconds) ---" >> "${LOGFILE}"

cd "${WORKSPACE}"

claude -p "Read HEARTBEAT.md and execute the appropriate checks \
for the current time ($(date +'%H:%M %Z')). Update COORDINATION.md \
if needed." \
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

WORKSPACE="$HOME/workspace"
LOGDIR="${WORKSPACE}/automations/logs"

mkdir -p "${LOGDIR}"
cd "${WORKSPACE}"

claude -p "Execute the daily-briefing command. Check all project \
content calendars, review COORDINATION.md, and write a morning \
summary to scratch/daily-briefing-latest.md." \
  --allowedTools "Read,Edit,Bash,Glob,Grep,WebSearch" \
  --max-turns 15 \
  --max-budget-usd 3.00 \
  --output-format text \
  >> "${LOGDIR}/daily-$(date +%Y%m%d).log" 2>&1
```

### `automations/weekly-rollup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

WORKSPACE="$HOME/workspace"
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

### macOS: launchd plist files

#### `automations/launchd/com.claude.heartbeat.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.claude.heartbeat</string>
    <key>Program</key>
    <string>/Users/<USERNAME>/workspace/automations/heartbeat.sh</string>
    <key>StartInterval</key>
    <integer>1800</integer>
    <key>StandardOutPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/heartbeat-launchd.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/heartbeat-launchd-error.log</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/Users/<USERNAME>/.local/bin</string>
    </dict>
</dict>
</plist>
```

#### `automations/launchd/com.claude.daily.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.claude.daily</string>
    <key>Program</key>
    <string>/Users/<USERNAME>/workspace/automations/daily-briefing.sh</string>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>7</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/daily-launchd.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/daily-launchd-error.log</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/Users/<USERNAME>/.local/bin</string>
    </dict>
</dict>
</plist>
```

> **Important:** Replace `<USERNAME>` with your actual macOS username in
> the plist files. launchd does not expand `$HOME` or `~` in plist values.

### Linux: cron alternative

If you're on Linux, skip the launchd plists and use cron instead:

```bash
# Edit crontab
crontab -e

# Add these lines (adjust paths and times):
*/30 * * * * /home/<USERNAME>/workspace/automations/heartbeat.sh
0 7 * * * /home/<USERNAME>/workspace/automations/daily-briefing.sh
0 10 * * 0 /home/<USERNAME>/workspace/automations/weekly-rollup.sh
```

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

## 12. Local Setup Instructions

### Prerequisites

- **Claude Code** installed. If not:
  ```bash
  curl -fsSL https://claude.ai/install.sh | bash
  ```
- **Bun** installed (required for Telegram plugin). If not:
  ```bash
  curl -fsSL https://bun.sh/install | bash
  ```
  On Linux, `unzip` must be installed first (`sudo apt-get install -y unzip`).
- **Authenticated** with Claude Code:
  ```bash
  claude auth login
  ```
  Complete the browser OAuth flow. That's it — no token to copy when running
  locally, since Claude Code stores the session automatically.

### Step 1: Scaffold the workspace

Feed this document to Claude Code and ask it to scaffold everything:

```bash
cd ~/workspace   # or let Claude Code create it
claude
# "Set up my agent workspace using this guide"
```

Claude Code will create all files in `~/.claude/` and `~/workspace/`,
replacing placeholders with your actual values.

### Step 2: Verify

```bash
cd ~/workspace
claude -p "Read COORDINATION.md and say hello" --output-format text --max-turns 1
```

### Step 3: Set up Telegram (optional, see §13)

### Step 4: Set up automation (optional)

#### macOS (launchd)

```bash
# Make scripts executable
chmod +x ~/workspace/automations/*.sh

# Copy plist files to LaunchAgents (runs as your user)
cp ~/workspace/automations/launchd/*.plist ~/Library/LaunchAgents/

# Load them
launchctl load ~/Library/LaunchAgents/com.claude.heartbeat.plist
launchctl load ~/Library/LaunchAgents/com.claude.daily.plist

# Verify
launchctl list | grep claude
```

To stop automation:
```bash
launchctl unload ~/Library/LaunchAgents/com.claude.heartbeat.plist
launchctl unload ~/Library/LaunchAgents/com.claude.daily.plist
```

#### Linux (cron)

```bash
chmod +x ~/workspace/automations/*.sh
crontab -e
# Add:
# */30 * * * * ~/workspace/automations/heartbeat.sh
# 0 7 * * * ~/workspace/automations/daily-briefing.sh
```

**Note:** Automation only runs while your machine is awake. If you close
your laptop, heartbeats and daily briefings pause until you open it again.
This is fine for most use cases. If you need always-on, use the VPS guide.

---

## 13. Telegram Channel Setup (Optional)

Telegram lets you interact with your agent from your phone. It's entirely
optional — you can always use Claude Code directly in the terminal.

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

```bash
cd ~/workspace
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

Relaunch Claude Code with the `--channels` flag. This starts the Telegram
bot polling — without this flag, the bot token is saved but the bot is
not listening.

```bash
cd ~/workspace
claude --channels plugin:telegram@claude-plugins-official
```

You should see a green line:
`Listening for channel messages from: plugin:telegram@claude-plugins-official`

**If it says "plugin not installed"** — you skipped `/reload-plugins` in
Phase 1. Exit, run `claude` without the flag, do `/reload-plugins`, exit
again, and retry with `--channels`.

Now pair your Telegram account:

1. DM your bot on Telegram — it replies with a 6-character pairing code
2. In the Claude Code terminal session, type:
   `/telegram:access pair <code>`
3. Lock access so only you can use the bot:
   `/telegram:access policy allowlist`

Send a test message to verify the bot responds.

### Running Telegram in the background

When you close the terminal, the Telegram session ends. To keep it running:

**macOS — run in a terminal tab or use tmux/screen:**

```bash
# Using tmux (recommended)
tmux new-session -d -s claude-telegram \
  'cd ~/workspace && claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions'

# Reattach later
tmux attach -t claude-telegram
```

**macOS — launchd (always-on while logged in):**

Create `~/Library/LaunchAgents/com.claude.telegram.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.claude.telegram</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/<USERNAME>/.local/bin/claude</string>
        <string>--channels</string>
        <string>plugin:telegram@claude-plugins-official</string>
        <string>--dangerously-skip-permissions</string>
    </array>
    <key>WorkingDirectory</key>
    <string>/Users/<USERNAME>/workspace</string>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/session.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/<USERNAME>/workspace/automations/logs/session-error.log</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/Users/<USERNAME>/.local/bin:/Users/<USERNAME>/.bun/bin</string>
    </dict>
</dict>
</plist>
```

Load it:
```bash
launchctl load ~/Library/LaunchAgents/com.claude.telegram.plist
```

> Replace `<USERNAME>` with your actual macOS username. launchd does not
> expand `$HOME` or `~` in plist values.

### Gotchas

- **Requires Bun**, not Node.js — the plugin uses Bun as its runtime
- **Two-phase setup is mandatory** — configure in normal session, then
  relaunch with `--channels`. Skipping the relaunch is the #1 reason the
  bot appears unresponsive.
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
  `--dangerously-skip-permissions` for unattended Telegram sessions
- **Photos are compressed** — send as "document" for originals
- **`/reload-plugins` before `/telegram:configure`** — the configure skill
  is loaded by the plugin. If you skip the reload, you get "Unknown skill"
- **Watch for `settings.local.json`** — Claude Code sessions can create
  this file when you approve tool permissions interactively. It may contain
  an allow list that breaks Telegram. If the bot stops working after a
  session where you approved tools, check for and delete this file.
- **Local-only caveat** — if your machine sleeps or shuts down, the bot
  stops responding. For always-on, use the VPS guide.

---

## 14. Usage Budget Management

Claude Code uses your **included subscription allowance** — the same pool
as your Claude.ai web and desktop usage. It does NOT automatically charge
extra.

If you exhaust your included allowance, Claude Code will prompt you to opt
in to "extra usage" at API rates. This requires explicit consent. You are
never charged automatically.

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

## 15. Known Limitations & Workarounds

### Machine must be awake

Unlike a VPS, your local machine sleeps. Heartbeats, daily briefings, and
the Telegram bot all pause when the lid closes.

--> If you need always-on, use the VPS guide instead.
--> For most workflows, this is fine — the heartbeat catches up on wake.

### No persistent conversation history

Each session starts fresh. COORDINATION.md and auto-memory provide
partial continuity.

--> Write important decisions to project docs or COORDINATION.md explicitly.

### Shared usage budget

Heavy automation usage competes with your interactive Claude.ai usage.

--> Monitor with `/status`. Tune heartbeat frequency. Use `--max-budget-usd`.

### Subagent spawn latency

Each spawn adds 10-30 seconds.

--> The orchestrator handles simple tasks directly. Subagents only
spawn for deep work where the delay is justified.

### Telegram reliability (if using)

The Telegram channel plugin has no message queue or retry logic.
Messages sent while the session is down are lost.

--> Use the terminal for critical tasks. Telegram is a convenience layer.

### Model lock-in

Claude Code only uses Claude models. No fallback to other providers.

--> For tasks where model diversity matters, run a separate lightweight
tool alongside Claude Code. For most use cases, Claude is sufficient.

### Claude Code auto-updates

Updates could temporarily break the Telegram session.

--> Pin a specific version if stability is critical.

---

## 16. Customization Guide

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
