# Claude Code Agent Dashboard — Blueprint

> **A visual dashboard for your Claude Code agent workspace.**
>
> Point Claude Code at this file and it will build a web dashboard
> that reads your workspace files and renders them as a visual interface.
> Kanban board, project cards, session logs, heartbeat status — all
> from the plain markdown files already on disk.

---

## Instructions for Claude Code

**You are reading this because a user wants a web dashboard for their
agent workspace. Build it exactly as specified below.**

### Prerequisites

- The user must have a Claude Code agent workspace set up (see the
  VPS or local setup blueprints)
- **Bun** must be installed (used as the server runtime)
- The workspace must have: `COORDINATION.md`, `projects/` directory,
  `automations/logs/`, and optionally `HEARTBEAT.md`

### What to ask the user

1. **Where is the workspace?** (e.g. `~/workspace/`)
2. **What port?** Default 3333. Check nothing else is using it.
3. **Agent name?** For the hero section display. Default: "CLAUDE"
4. **Access method?** Tailscale (no auth needed), SSH tunnel, or
   public (add basic auth)

### Where to build

Create everything in `<workspace>/dashboard/`.

---

## Tech Stack

- **Backend**: Bun server (TypeScript) — reads workspace markdown, serves JSON API + static files
- **Frontend**: React + Vite + Tailwind CSS
- **No external dependencies** beyond React, Vite, and Tailwind
- **No database** — reads markdown files directly from disk

---

## Design Specification

### Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `bg` | `#1a1a2e` | Page background |
| `surface` | `#16162a` | Card backgrounds |
| `border` | `#2a2a4a` | Borders, dividers |
| `accent` | `#E8836B` | Primary accent — highlights, active states, pixel art |
| `accent-gold` | `#c4956a` | Secondary accent — tags, badges |
| `text-primary` | `#e8e6e3` | Main text |
| `text-secondary` | `#8b8b9e` | Muted text, captions |
| `success` | `#4ade80` | Online, completed |
| `warning` | `#fbbf24` | In progress, attention |
| `error` | `#ef4444` | Blocked, errors |

### Typography

- Font: `'JetBrains Mono', 'SF Mono', monospace`
- Load JetBrains Mono from Google Fonts in index.html
- Monospace everywhere — this is a terminal-aesthetic dashboard

### Overall Aesthetic

Dark, clean, monospace. Like a premium terminal dashboard. The feel of
Claude Code's own terminal UI — dark navy background, warm terracotta
accents, pixel art touches. Not corporate, not playful. Technical and
confident.

---

## Page Layout

### 1. Hero Section (above the fold)

A full-width hero that makes an immediate visual impact.

**Structure:**
- **Top bar**: `$` prompt symbol, session status with pulsing dot (green
  if heartbeat is recent, gray if idle), current time and date on the right
- **Center**: Large pixel art text rendering the agent name (default
  "CLAUDE") using terracotta-colored blocks with gradient fills and
  subtle glow. Each letter is defined as a 5x7 pixel grid, rendered as
  individual div elements.
- **Tagline**: Below the pixel text, small tracked uppercase text:
  `headless agent // vps` (adjust to match the user's setup)
- **Status pills**: Row of small rounded badges showing: status
  (online/idle), project count, active tasks, blocked tasks, last
  heartbeat time
- **Background effects**: Subtle radial gradient glow (terracotta, 8%
  opacity) emanating from behind the pixel text. CRT scanline overlay
  (repeating horizontal lines, very subtle).

**Pixel art letter definitions** (5 wide x 7 tall, 1 = filled, 0 = empty):

```
C: [[0,1,1,1,0],[1,0,0,0,1],[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,1],[0,1,1,1,0]]
L: [[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,0],[1,0,0,0,0],[1,1,1,1,1]]
A: [[0,1,1,1,0],[1,0,0,0,1],[1,0,0,0,1],[1,1,1,1,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1]]
U: [[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[0,1,1,1,0]]
D: [[1,1,1,1,0],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,0,0,0,1],[1,1,1,1,0]]
E: [[1,1,1,1,1],[1,0,0,0,0],[1,0,0,0,0],[1,1,1,1,0],[1,0,0,0,0],[1,0,0,0,0],[1,1,1,1,1]]
```

Add more letters as needed for the user's chosen agent name. Each filled
pixel is a div with:
- Gradient: `linear-gradient(135deg, #f0a085 0%, #E8836B 40%, #c96b55 100%)`
- Inner shadow: `inset 1px 1px 0 rgba(255,255,255,0.15), inset -1px -1px 0 rgba(0,0,0,0.2)`
- Outer glow: `0 0 8px rgba(232,131,107,0.5)`
- Border: `1px solid rgba(160,80,60,0.5)`

### 2. Kanban Board

Three-column task board parsed from `COORDINATION.md`.

**Columns:**
- **In Progress** (warning dot) — from `## In Progress` section
- **Blocked** (error dot) — from `## Blocked` section
- **Recently Completed** (success dot) — from `## Recently Completed` section

**Cards:**
- Project name as a colored tag (use accent for first project, accent-gold
  for second, rotate colors for more)
- Task description
- Date (started/completed)
- Blocked cards show the reason in error color text
- Completed cards are slightly muted (lower opacity)

**Notes panel:** If `## Notes for Next Session` has content, show it as a
subtle card below the kanban with an accent-gold left border.

**Empty state:** Columns with no items show a muted placeholder like
"No tasks" centered vertically.

### 3. Project Cards

Grid of cards, one per project in the `projects/` directory.

**Each card shows:**
- Project name (from folder name)
- Description (first non-title line from the project's `CLAUDE.md`)
- Count of files in `content/drafts/`
- Next calendar item (parsed from `content/calendar.md` if it exists)
- Last modified date

### 4. Session Activity

**Today's log:** Render the content of today's session log
(`automations/logs/session-YYYY-MM-DD.md`) as formatted markdown-like
entries. If no log exists for today, show "No sessions today."

**Session index:** List recent entries from `automations/logs/INDEX.md`
(one line per day). Clicking a day loads that day's full log via the API.

**Heartbeat indicator:** Show last heartbeat time and status. Green if
within last 60 minutes, yellow if within last 2 hours, gray otherwise.

### 5. Footer

Simple footer: "Powered by Claude Code" with a terracotta accent on
"Claude Code". Workspace path on the right.

---

## Backend API

The server reads files from the workspace root (one directory up from
the dashboard directory).

Use `Bun.serve()` and `Bun.file()` — no frameworks.

Listen on `0.0.0.0:<PORT>` so it's accessible via Tailscale or LAN.

### `GET /api/coordination`

Parse `COORDINATION.md` by section headers. Extract task items from
markdown list format: `- [ ] [Project] Task — started YYYY-MM-DD` or
`- [x] [Project] Task — completed YYYY-MM-DD`. Blocked items have
`blocked on: reason` after the task.

```json
{
  "inProgress": [{"project": "...", "task": "...", "date": "..."}],
  "blocked": [{"project": "...", "task": "...", "reason": "..."}],
  "recentlyCompleted": [{"project": "...", "task": "...", "date": "..."}],
  "notes": "raw markdown string"
}
```

### `GET /api/projects`

Scan the `projects/` directory. For each subdirectory, read its
`CLAUDE.md` for the description, count files in `content/drafts/`,
parse `content/calendar.md` for calendar items, and get the last
modified timestamp.

```json
[{
  "name": "project-name",
  "description": "First non-title line from CLAUDE.md",
  "recentDrafts": ["filename.md", ...],
  "calendarItems": [{"date": "...", "type": "...", "topic": "...", "status": "..."}],
  "lastModified": "ISO date"
}]
```

### `GET /api/logs`

Read `automations/logs/INDEX.md` for the session index. Check for
today's and yesterday's session logs. Check the most recent heartbeat
log for status.

```json
{
  "index": [{"date": "YYYY-MM-DD", "summary": "..."}],
  "today": "full content of today's session log or null",
  "heartbeat": {"lastRun": "ISO date", "status": "ok|warning|error"}
}
```

### `GET /api/logs/:date`

Return the full session log for a specific date.

### `GET /api/status`

Aggregate status from all other data sources.

```json
{
  "agent": "agent name",
  "uptime": "current ISO date",
  "workspace": "~/workspace",
  "projects": 3,
  "activeTasks": 4,
  "blockedTasks": 2,
  "lastSession": "YYYY-MM-DD",
  "lastHeartbeat": "ISO date"
}
```

### Static file serving

Serve the built frontend from `dist/`. Any path not matching `/api/*`
should serve `dist/index.html` (SPA fallback).

### Error handling

Missing files return empty data, never crash the server. A partially
set up workspace should still render — just with empty sections.

---

## File Structure

```
dashboard/
├── package.json
├── server.ts
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
├── postcss.config.js
├── index.html
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── index.css
    ├── components/
    │   ├── HeroSection.tsx
    │   ├── KanbanBoard.tsx
    │   ├── KanbanColumn.tsx
    │   ├── KanbanCard.tsx
    │   ├── ProjectCards.tsx
    │   ├── ProjectCard.tsx
    │   ├── SessionActivity.tsx
    │   └── Footer.tsx
    ├── hooks/
    │   └── useApi.ts
    └── types.ts
```

---

## Build & Run

```bash
cd <workspace>/dashboard
npm install
npm run build        # Vite builds to dist/
bun server.ts        # Serves API + static files
```

For development (hot reload):
```bash
# Terminal 1:
bun server.ts
# Terminal 2:
npm run dev          # Vite dev server with API proxy to localhost:<PORT>
```

Configure the Vite dev server to proxy `/api` requests to the Bun server.

---

## Auto-refresh

The frontend should poll all API endpoints every 30 seconds using a
custom `useApi` hook. This keeps the dashboard live without websockets.

---

## Deployment as a Service

### systemd (VPS)

```ini
[Unit]
Description=Claude Code Agent Dashboard
After=network-online.target

[Service]
Type=simple
User=<USERNAME>
WorkingDirectory=<WORKSPACE>/dashboard
ExecStart=<HOME>/.bun/bin/bun server.ts
Restart=on-failure
RestartSec=10
Environment=DASHBOARD_PORT=3333

[Install]
WantedBy=multi-user.target
```

### launchd (macOS)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.claude.dashboard</string>
    <key>ProgramArguments</key>
    <array>
        <string><HOME>/.bun/bin/bun</string>
        <string>server.ts</string>
    </array>
    <key>WorkingDirectory</key>
    <string><WORKSPACE>/dashboard</string>
    <key>KeepAlive</key>
    <true/>
    <key>EnvironmentVariables</key>
    <dict>
        <key>DASHBOARD_PORT</key>
        <string>3333</string>
    </dict>
</dict>
</plist>
```

Replace `<USERNAME>`, `<HOME>`, and `<WORKSPACE>` with actual values.

---

## Notes

- The dashboard reads files but never writes them. It's a read-only view.
- No auth is needed if accessed via Tailscale or SSH tunnel. For public
  access, add HTTP basic auth to the Bun server.
- The pixel art text is generated from grid definitions — add more letter
  grids to support any agent name.
- The data auto-refreshes every 30 seconds. No manual reload needed.
- Port can be configured via the `DASHBOARD_PORT` environment variable.
