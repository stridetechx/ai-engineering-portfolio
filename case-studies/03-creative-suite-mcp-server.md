# 03 · Creative-suite MCP server: Claude edits my videos in Premiere Pro

| | |
|---|---|
| **What it is** | My own tool layer between Claude and Adobe Premiere Pro / After Effects. Claude reads the project, cuts, places clips, adds effects, transitions, markers and motion graphics, and exports. |
| **My role** | Solo: protocol design, MCP server, Premiere plugin panel, After Effects bridge, packaging |
| **Stack** | TypeScript, Model Context Protocol SDK, WebSocket (localhost only), Adobe UXP plugin, AppleScript `DoScript` + ExtendScript |
| **Status** | v0.5: ~55 tools across Premiere and After Effects. Used to edit a complete YouTube video. |

## Proof: a full video edited by Claude
[![Introduction – Billion Dollar PDFs (edited by Claude in Premiere through this MCP server)](https://img.youtube.com/vi/IEypkLoI4aI/maxresdefault.jpg)](https://www.youtube.com/watch?v=IEypkLoI4aI)

**[Introduction – Billion Dollar PDFs](https://www.youtube.com/watch?v=IEypkLoI4aI)**: every graphic and sound effect in this video was added by Claude, working in Premiere through this server.

## Problem
I make talking-head YouTube videos. A lot of editing is mechanical: import, build the sequence, cut on what was said, add titles, graphics and sound effects, export. I wanted an AI agent to do that work inside the real editing software, not in some separate tool. The third-party Premiere MCP servers I tried were unreliable or gave the model a raw "run any script" tool, so I built my own.

## Constraints
- **Local only.** Media and projects never leave the machine; the bridge listens on `127.0.0.1` only.
- **No arbitrary-code tool.** The agent gets named, typed commands, never "eval this". That's safer, and the model picks tools more reliably.
- **Two very different host APIs.** Premiere has the modern UXP plugin API. After Effects only has ExtendScript, reached through AppleScript.

## Architecture
```mermaid
flowchart LR
  C[Claude Desktop / Claude Code] -- MCP stdio --> S[MCP server<br/>TypeScript]
  C2[Second Claude client] -- MCP stdio --> S2[Server copy in relay mode]
  S2 -- forwards commands --> S
  S -- WebSocket 127.0.0.1 --> P[Claude Bridge panel<br/>UXP plugin inside Premiere]
  S -- osascript DoScript --> AE[Fixed command table<br/>in After Effects]
  AE -- temp JSON reply --> S
```

- **Premiere:** a panel called "Claude Bridge" runs inside Premiere, keeps a WebSocket open to the server, and runs each command through Premiere's scripting API.
- **After Effects:** `DoScript` always returns 0, so it can't carry results. Each command writes its reply to a temp JSON file that the server reads back. That gives real return values and real errors.
- **Relay mode:** if a second Claude client starts a second copy of the server, that copy finds the port taken and connects to the first one as a relay. The first copy forwards its commands to the panel and sends the answers back, so two clients can share one Premiere.

## What Claude can do (~55 tools)
| Area | Tools (examples) |
|---|---|
| Project | create / save project, project info, list items, import media |
| Timeline | create sequence, insert clip, razor, split edit, trim, ripple-delete a range, remove clip, rename track |
| Look | list and add video effects and transitions, set effect parameters, portrait (9:16) effect |
| Transcript | transcribe a clip, read the transcript, so Claude cuts on *what was said*, not timecodes |
| Markers and output | add markers, export a frame, export the sequence |
| After Effects | new comp, text, shape and footage layers, keyframe animation, text animators, expressions, presets, precompose, render |

Tool design *is* the AI integration here. Small, well-named tools with typed inputs and descriptions written for the model make the agent's plans predictable and easy to debug.

## Problems I solved
| Problem | Fix |
|---|---|
| The panel wouldn't connect at all | Tracked it to a naming conflict in the plugin code |
| Premiere rejected the plugin's network permission | Rewrote the manifest's network permission in the form Premiere accepts |
| A second Claude client couldn't start the server: port already in use | Added relay mode, so a second copy forwards through the first |
| After Effects can't return values from `DoScript` | Each command writes its reply to a temp JSON file the server reads back |

## Packaging
- The server installs with a double-click as a Claude Desktop extension (`.mcpb`).
- The panel installs as a Creative Cloud plugin (`.ccx`), with the version bumped on every build so Premiere reloads it.
- Automated tests run the server against a simulated panel; dev scripts run any tool against real Premiere or After Effects.

## Results
- A complete YouTube video edited by Claude, with all graphics and sound effects added through this server
- ~55 tools: 8 at the first release → 55 at v0.5
- Zero arbitrary-code surface: every action is a named, typed command

## What I'd do next
- Turn recorded editing sessions into replayable test fixtures, so each tool change is regression-tested against real projects
- Add audio tools (levels, ducking) so the whole edit, sound included, can be done in one pass
