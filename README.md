# Claude Code Agent Setup Guides

Run Claude Code as a headless personal AI agent with Telegram as your chat interface. Three guides for three starting points.

## The Guides

### [VPS Setup Guide](claude-code-vps-agent-generic.md)
Starting from scratch on a VPS. Always-on agent with systemd services, Telegram bot, automated heartbeat, and daily/weekly scheduled tasks. Feed this file to Claude Code and it walks you through the entire setup.

### [Local Setup Guide](claude-code-local-agent-generic.md)
Same architecture, running on your own machine. Uses launchd (macOS) or cron (Linux) instead of systemd. Telegram is optional. Trade-off: only runs while your machine is awake.

### [OpenClaw Migration Guide](claude-code-openclaw-migration.md)
Already running OpenClaw? Point Claude Code at your existing workspace and this file. It reads your agents, configs, brand docs, and cron jobs, then rebuilds everything as a native Claude Code workspace.

## What This Is

An orchestrator + subagent architecture for Claude Code that handles:

- **Multi-project management** via a single orchestrator that delegates to specialist subagents
- **Session continuity** via a structured memory protocol (COORDINATION.md + session logs + auto-memory)
- **Proactive monitoring** via a heartbeat that checks deadlines, calendars, and task status
- **Weekly rollups** that surface patterns across sessions
- **Telegram integration** so you can interact with your agent from your phone

## How To Use

1. Pick the guide that matches your situation
2. Open Claude Code
3. Point it at the guide file and say "set this up for me"
4. Answer its questions (name, timezone, what you do, project names)
5. It handles the rest

## Architecture

```
YOU (Terminal / Telegram)
        |
  ORCHESTRATOR (~/workspace/)
  Handles simple tasks directly
  Delegates deep work to subagents
        |
  +-----+-----+-----+-----+
  |     |     |     |     |
  v     v     v     v     v
Subagents (content, research, analysis, etc.)
  |
  v
PROJECT FOLDERS (each with own context + docs)
```

The orchestrator reads COORDINATION.md at session start, delegates to subagents for deep work, writes session logs at session end, and maintains continuity across sessions. A separate heartbeat process runs on a timer to check for urgent tasks and maintain the memory index.

## Key Features

**Memory protocol** — Three-layer system: auto-memory for preferences, session logs for history, COORDINATION.md for active state. The heartbeat maintains a searchable index and prunes stale items.

**Deny-list permissions** — When using Telegram with `--dangerously-skip-permissions`, use deny-lists only in settings.json. Allow-lists silently block Telegram plugin tools (the #1 debugging headache).

**Two-phase Telegram setup** — Configure in a normal session, then relaunch with `--channels`. The bot won't respond until phase 2.

**Customizable** — The project structure and subagent roster are examples. The core infrastructure (COORDINATION.md, memory protocol, heartbeat, session logs) is what matters. Swap everything else.

## Requirements

- [Claude Code](https://claude.ai/download) installed
- Claude Pro, Max, or Team subscription
- [Bun](https://bun.sh) (required for Telegram plugin)
- A VPS (for the VPS guide) or macOS/Linux machine (for the local guide)

## Credits

Built by [Matthew Downie](https://x.com/MetaMattz_). Scaffolded, debugged, and documented with Claude Code.
