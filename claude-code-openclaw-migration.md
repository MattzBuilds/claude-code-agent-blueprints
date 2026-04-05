# OpenClaw → Claude Code Migration Guide

> **Your OpenClaw setup is dead. Here's how to bring it back to life
> on Claude Code's official tooling.**
>
> Point Claude Code at your existing OpenClaw workspace and this file.
> It will read your agents, configs, brand docs, and cron jobs, then
> rebuild everything as a native Claude Code workspace.

---

## Instructions for Claude Code

**You are reading this because a user wants to migrate their OpenClaw
setup to Claude Code. Follow this protocol exactly.**

### Phase 1: Discover the OpenClaw workspace

Ask the user where their OpenClaw workspace lives. Common locations:

- `~/.openclaw/` or `~/.openclaw-agency/`
- A Docker volume (e.g. `~/docker/agency/data/`)
- A mounted directory with a `.openclaw/` subfolder

Look for the entry point: `openclaw.json` (either at the workspace root
or inside `.openclaw/`). This file defines all agents, channels, cron
jobs, and tool configs.

Read these files to understand the setup:

1. **`openclaw.json`** — agent list, models, channels, cron jobs, tools
2. **Top-level markdown files** — `IDENTITY.md`, `AGENTS.md`, `CLAUDE.md`,
   `HEARTBEAT.md`, `ARCHITECTURE.md`
3. **Each agent's directory** (``.openclaw/agents/<id>/``) — read at minimum:
   - `SOUL.md` (identity + instructions — the most important file)
   - `USER.md` (user context)
   - `TOOLS.md` (tool-specific notes)
   - `MEMORY.md` (long-term memory — migrate key entries)
4. **Cron jobs** — `.openclaw/cron/jobs.json`
5. **Skills** — `.openclaw/skills/*/SKILL.md`
6. **Project docs** — anything in `brand/`, `config/`, `content/`, `docs/`
   or similar directories

### Phase 2: Map to Claude Code structure

Use this mapping table. Not everything maps 1:1 — some OpenClaw concepts
are built into Claude Code, and some need to be adapted.

#### Agent mapping

| OpenClaw | Claude Code | Notes |
|----------|-------------|-------|
| `.openclaw/agents/<id>/SOUL.md` | `~/.claude/agents/<name>.md` | Convert to agent file with frontmatter (model, tools). Body = SOUL.md content minus OpenClaw-specific references. |
| `openclaw.json` → agent `model` | Agent frontmatter `model:` field | Map model names: `anthropic/claude-opus-4-6` → `opus`, `anthropic/claude-sonnet-4-6` → `sonnet`, `anthropic/claude-haiku-3-5` → `haiku` |
| `openclaw.json` → agent `tools.profile` | Agent frontmatter `tools:` list | `full` → all tools. `coding` → Read, Edit, Glob, Grep, Bash. `minimal` → Read, Glob, Grep. Add WebSearch if agent had `web` tools. |
| Agent's `AGENTS.md` | Built into Claude Code | Session startup, memory protocol are handled natively. Skip. |
| Agent's `USER.md` | Merge into `~/.claude/CLAUDE.md` | User context goes in the global identity file. |
| Agent's `MEMORY.md` | Claude Code auto-memory | Key entries can be seeded into `~/.claude/projects/<hash>/memory/` but it's often better to start fresh and let the agent build its own memory. |
| Agent's `TOOLS.md` | Agent `.md` body or workspace rules | Tool-specific notes go into the agent's instructions or into `.claude/rules/`. |
| Agent's `ARCHITECTURE.md` | `~/workspace/knowledge/` | Reference material for the knowledge base. |
| Agent's `SYSTEM_BIBLE.md` | `~/workspace/COORDINATION.md` | Running state and decisions. Migrate open items only — historical log can be archived. |

#### Workspace mapping

| OpenClaw | Claude Code | Notes |
|----------|-------------|-------|
| `IDENTITY.md` | `~/.claude/CLAUDE.md` | Agent identity goes in the global config. |
| `CLAUDE.md` (brand voice/content bible) | `projects/<project>/docs/brand-voice.md` or `knowledge/brand-voice.md` | If it's project-specific, put it in the project folder. If cross-project, put it in knowledge/. |
| `HEARTBEAT.md` | `~/workspace/HEARTBEAT.md` | Same concept. Adapt references from OpenClaw cron to Claude Code heartbeat scripts. |
| `AGENTS.md` (startup protocol) | Built into Claude Code | Memory, session start, red lines are handled natively. Skip. |
| `brand/` | `projects/<project>/docs/` | Brand assets and docs. |
| `config/` | `projects/<project>/docs/` or `knowledge/` | Current offers, account lists, etc. |
| `content/` | `projects/<project>/content/` | Content pipeline — drafts, published, calendar. |
| `outputs/` | `projects/<project>/content/drafts/` | Agent output files. |
| `research/` | `projects/<project>/docs/` or `knowledge/` | Research data. Note: SQLite databases won't migrate cleanly — extract key data to markdown. |
| `.openclaw/skills/` | `~/.claude/skills/` | Skills map directly. Copy the SKILL.md files. |

#### Channels mapping

| OpenClaw | Claude Code | Notes |
|----------|-------------|-------|
| Discord channel | Telegram (or terminal) | Claude Code doesn't have a Discord plugin. Telegram is the official channel. The user will need a Telegram bot. |
| Discord channel routing (per-channel agents) | Orchestrator pattern | OpenClaw could route different Discord channels to different agents. Claude Code uses one orchestrator that delegates to subagents. |
| `channels.discord.dm` | `/telegram:access` allowlist | Access control. |
| Device pairing | `/telegram:access pair` | Same concept, different mechanism. |

#### Cron mapping

| OpenClaw | Claude Code | Notes |
|----------|-------------|-------|
| `.openclaw/cron/jobs.json` | Shell scripts + systemd timers (VPS) or launchd/cron (local) | Each cron job becomes a `claude -p "..."` call in a shell script. |
| Cron `agentTurn` payload | `claude -p` prompt argument | The message field becomes the `-p` prompt. |
| Cron `sessionTarget: "isolated"` | Default for `claude -p` | Each `-p` call is already isolated. |
| Cron retry logic | systemd `Restart=on-failure` or script-level retry | OpenClaw had built-in retry. Claude Code scripts need explicit retry logic or systemd restart. |
| Cron chain (agent A triggers agent B) | Sequential steps in a single `claude -p` prompt, or separate scripts | OpenClaw could chain agents. In Claude Code, either describe the full pipeline in one prompt or use separate timed scripts. |

### Phase 3: Gather user input

Before creating files, ask the user:

1. **What to keep vs skip?** Some agents/cron jobs may be obsolete or
   broken. Ask which agents they actually want to migrate.
2. **Telegram bot token** — or if they still need to create one.
3. **Project organization** — was this one project or multiple? How should
   the content/docs be organized?
4. **VPS or local?** Determines automation approach (systemd vs launchd).
5. **Discord → Telegram transition** — are they OK losing Discord channel
   routing? Do they need the multi-channel separation or is one Telegram
   bot sufficient?

### Phase 4: Scaffold the Claude Code workspace

Create the full workspace structure. For each OpenClaw agent:

1. Read the agent's `SOUL.md` completely
2. Extract the core identity and instructions
3. Remove OpenClaw-specific references:
   - `sessions_send` → Claude Code uses the Agent tool natively
   - Discord posting → replace with "write to disk and report back"
   - `web_search` / `web_fetch` / `browser` → `WebSearch` tool
   - SQLite references → adapt to markdown file storage (or keep if
     the user wants to maintain SQLite)
   - OpenClaw memory protocol → remove (Claude Code handles this)
   - `HEARTBEAT_OK` → remove (not needed)
   - Session/compaction references → remove (handled natively)
4. Create the agent `.md` file with proper frontmatter:

```markdown
---
model: <mapped-model>
tools:
  - Read
  - Edit
  - Glob
  - Grep
  - Bash
  - WebSearch
---

# <Agent Name>

<Adapted SOUL.md content>
```

5. For the orchestrator agent — its SOUL.md content becomes the
   workspace `CLAUDE.md` (not a subagent file), since the main Claude
   Code session IS the orchestrator.

### Phase 5: Migrate content and docs

1. Copy brand docs, config files, and reference material to the
   appropriate project or knowledge folder.
2. Archive old outputs — don't delete, but move to a clear archive
   location.
3. Extract any useful data from SQLite databases to markdown
   (optional — only if the user wants it).
4. Migrate the content calendar if one exists.

### Phase 6: Set up automation

Convert each OpenClaw cron job to a Claude Code automation:

1. Extract the cron schedule and prompt from `jobs.json`
2. Create a shell script for each job (see automation templates below)
3. Set up systemd timers (VPS) or launchd plists (macOS)

### Phase 7: Handle the channel transition

OpenClaw users are used to Discord. Claude Code uses Telegram. Key
differences to communicate:

- **No channel routing** — OpenClaw could post to different Discord
  channels (#research, #content-ideas, #system-log). Claude Code has
  one Telegram conversation. The orchestrator should write categorized
  output to disk and send summaries via Telegram.
- **No multi-agent channels** — OpenClaw bound different agents to
  different channels. Claude Code uses one orchestrator that delegates.
- **Access control** — Discord had user IDs and guild permissions.
  Telegram uses pairing codes and allowlists.

For users who want channel separation, suggest organizing output into
clearly named directories that mirror their old Discord channels:
```
projects/<project>/outputs/
├── research-intel/
├── action-items/
├── content-ideas/
├── scrape-highlights/
└── system-log/
```

---

## Key differences to explain to the user

### What's better in Claude Code

- **No API key management** — uses subscription allowance, not per-token
  billing. No OpenRouter, no API key rotation.
- **Native subagents** — no `sessions_send` or session routing. Just
  `@agent-name` or the Agent tool.
- **Auto-memory** — built-in, no need for manual memory protocols or
  pre-compaction flushes.
- **Rules with path scoping** — `.claude/rules/*.md` with glob patterns.
  More powerful than OpenClaw's per-agent AGENTS.md.
- **Official support** — Anthropic maintains this. No third-party
  dependency risk.
- **1M context window** — Opus 4.6 has 1M tokens. No compaction pressure.

### What's lost or different

- **Discord integration** — no official Discord plugin. Telegram only.
- **Multi-model fallbacks** — OpenClaw could chain `opus → sonnet →
  haiku`. Claude Code uses one model per agent (set in frontmatter).
- **SQLite storage** — OpenClaw agents could read/write SQLite natively.
  Claude Code agents can use SQLite via Bash, but it's not as seamless.
- **Cron chaining** — OpenClaw cron could trigger agent A, wait, then
  trigger agent B. Claude Code needs this described in a single prompt
  or managed via separate timed scripts.
- **Per-channel agent binding** — OpenClaw bound agents to specific
  Discord channels. Claude Code uses one orchestrator for everything.
- **Built-in web scraping tools** — OpenClaw had `browser` as a
  first-class tool. Claude Code has WebSearch but for browser automation,
  you'd add Playwright via MCP.

---

## Automation script template

For each migrated cron job, create a script like this:

```bash
#!/usr/bin/env bash
set -euo pipefail

WORKSPACE="$HOME/workspace"
LOGDIR="${WORKSPACE}/automations/logs"
LOGFILE="${LOGDIR}/<job-name>-$(date +%Y%m%d).log"

mkdir -p "${LOGDIR}"
echo "--- <Job Name> $(date -Iseconds) ---" >> "${LOGFILE}"

cd "${WORKSPACE}"

claude -p "<MIGRATED PROMPT FROM OPENCLAW CRON JOB>" \
  --allowedTools "Read,Edit,Bash,Glob,Grep,WebSearch" \
  --max-turns <APPROPRIATE LIMIT> \
  --max-budget-usd <BUDGET CAP> \
  --output-format text \
  >> "${LOGFILE}" 2>&1

echo "--- End $(date -Iseconds) ---" >> "${LOGFILE}"
```

When adapting the prompt from OpenClaw's cron `payload.message`:
- Replace `sessions_send` / spawn syntax with "spawn @agent-name"
- Replace Discord channel posting with "write output to <path>"
- Replace SQLite references with file-based storage
- Remove OpenClaw-specific instructions (session routing, delivery modes)
- Keep the core logic and sequencing

---

## Settings warning

> **Critical: deny-list only.** When using `--dangerously-skip-permissions`
> with Telegram, do NOT use a `permissions.allow` list in any
> `settings.json` file (global, workspace, or `settings.local.json`).
> An allow list silently blocks Telegram plugin tools — the bot shows
> "typing" then stops, with no error. Use deny-lists only.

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

## Telegram setup (two-phase process)

If the user hasn't set up Telegram yet:

### Phase 1: Install and configure (interactive session)

```bash
cd ~/workspace
claude
```

Inside Claude Code, run in this exact order:

```
/plugin install telegram@claude-plugins-official
/reload-plugins
/telegram:configure <bot-token>
```

Then exit and install plugin dependencies:

```bash
cd ~/.claude/plugins/marketplaces/claude-plugins-official/external_plugins/telegram
bun install
```

### Phase 2: Launch and pair

```bash
cd ~/workspace
claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions
```

1. DM the bot on Telegram — it replies with a 6-character code
2. In Claude Code: `/telegram:access pair <code>`
3. Lock it: `/telegram:access policy allowlist`

---

## Memory & session continuity

OpenClaw had a strong memory system (daily logs, MEMORY.md, pre-compaction
flush, SYSTEM_BIBLE.md). Claude Code's built-in auto-memory is more passive.
The workspace includes a memory protocol rule that bridges the gap:

**`.claude/rules/memory-protocol.md`** — enforces:
- **Session end protocol** — agent MUST update COORDINATION.md and write a
  session log to `automations/logs/session-YYYY-MM-DD.md` before any session
  ends. This replaces OpenClaw's daily memory logs and SYSTEM_BIBLE.md updates.
- **Session start protocol** — agent reads COORDINATION.md and recent session
  logs for continuity. Replaces OpenClaw's MEMORY.md + recent daily logs load.
- **Heartbeat memory maintenance** — once per day, the heartbeat reviews
  recent session logs, prunes stale COORDINATION.md items, and flags
  unrecorded decisions. Replaces OpenClaw's heartbeat memory review cycle.

**What maps where:**

| OpenClaw memory concept | Claude Code equivalent |
|---|---|
| `memory/YYYY-MM-DD.md` (daily logs) | `automations/logs/session-YYYY-MM-DD.md` |
| `MEMORY.md` (curated long-term) | Claude Code auto-memory (built-in) |
| `SYSTEM_BIBLE.md` (running decisions) | `COORDINATION.md` |
| Pre-compaction flush | Not needed — 1M context window on Opus means compaction is rare |
| Heartbeat memory maintenance | Built into HEARTBEAT.md as a daily task |

Additional memory features not present in OpenClaw:

- **Session log index** (`automations/logs/INDEX.md`) — one-line-per-day
  searchable index, maintained by heartbeat. Replaces manual grepping.
- **Weekly rollups** (`knowledge/weekly/YYYY-WNN.md`) — auto-generated
  weekly summaries surfacing patterns across sessions. Written by heartbeat
  on Sundays.
- **COORDINATION.md line cap** — heartbeat enforces a 100-line cap, pruning
  stale completed items automatically.

Make sure to include this rule when scaffolding. It's what makes the agent
feel like it remembers you.

---

## Checklist for the user

After migration, verify:

- [ ] All agents exist in `~/.claude/agents/` with correct model and tools
- [ ] Workspace CLAUDE.md has orchestrator behavior and project routing
- [ ] Memory protocol rule exists in `.claude/rules/memory-protocol.md`
- [ ] Brand docs and reference material are in the right project/knowledge folders
- [ ] HEARTBEAT.md is adapted (no OpenClaw references, includes memory maintenance)
- [ ] COORDINATION.md has current open items migrated from SYSTEM_BIBLE.md
- [ ] Automation scripts exist and are executable
- [ ] Telegram bot responds to messages
- [ ] `claude -p` test works from the workspace directory
- [ ] No `permissions.allow` lists in any settings.json
- [ ] Old OpenClaw workspace is archived (not deleted) in case anything was missed

---

## Customization Guide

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
