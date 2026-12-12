# 03 · Creative-suite MCP server: letting Claude edit in Premiere Pro and After Effects

| | |
|---|---|
| **Client** | Own tool, built for my YouTube editing workflow |
| **My role** | Solo: protocol design, server, Premiere panel, After Effects bridge |
| **Stack** | TypeScript, Model Context Protocol SDK, WebSocket, Adobe UXP plugin, AppleScript `DoScript` + ExtendScript |
| **Status** | v0.5.x in daily use: 55 tools (Premiere + After Effects), packaged as a one-click `.mcpb` extension |

## Problem
I edit talking-head videos. A lot of that is mechanical (import, lay out a sequence, add markers at transcript points, build title cards and motion graphics) and I wanted an AI agent to do it. The third-party Premiere MCP servers I tried were unreliable or exposed raw `eval`, so I built my own harness.

## Constraints
- **Local only.** Media and projects never leave the machine; the bridge listens on `127.0.0.1` only.
- **No arbitrary-code tool.** The agent gets named, typed commands, never "run this script". That makes it safer and the model's tool choice more reliable.
- **Two very different host APIs.** Premiere uses the modern UXP plugin API; After Effects only has ExtendScript, reached through AppleScript.

## Architecture
```mermaid
flowchart LR
  C[Claude Desktop / Claude Code] -- MCP stdio --> S[premiere-mcp-server<br/>TypeScript]
  S -- WebSocket 127.0.0.1 --> P[Claude Bridge panel<br/>UXP plugin inside Premiere]
  S -- osascript DoScript --> AE[claude-ae.jsx<br/>fixed command table in After Effects]
  AE -- temp JSON reply --> S
```

- **Premiere:** a UXP panel runs inside Premiere, holds a WebSocket to the server and executes commands like `premiere_insert_clip` and `premiere_export_sequence`.
- **After Effects:** `DoScript` always returns 0, so it can't carry results. Each command writes its reply to a temp JSON file that the server reads back. That gives real return values and real errors.

## AI integration
- **Tool design is the AI integration.** 55 small, well-named tools with typed inputs and descriptions written for the model (`premiere_list_project_items` is paged; `ae_*` tools map to one action each). Narrow tools make the agent's plans predictable and debuggable.
- **Transcript-aware editing:** a transcript module lets the agent place cuts and markers by what was *said*, not by timecode.
- **Dev harness:** `scripts/live.ts <tool> '<json>'` runs any built tool against real Premiere; `scripts/ae.ts` sends raw AE commands. I iterate on tool descriptions the way I'd iterate on a prompt.

## Deployment
- Distributed as an `.mcpb` bundle (one-click install in Claude Desktop) plus a versioned `.ccx` UXP panel.
- Semantic versions on both sides; the panel version is bumped on every rebuild so Premiere reloads it.

## Results
- **Tools:** 8 at v0.1 → 55 at v0.5
- **Editing tasks now done by the agent:** [fill in: e.g. rough cut assembly, chapter markers, lower-thirds, title cards]
- **Time saved per video:** [fill in]

## What I'd do next
- Record agent sessions as replayable test fixtures, so a tool change can be regression-tested against real projects.
