# Applied AI Engineering — Case Studies

> I build AI systems for real businesses: connect their tools, automate the workflow, put an agent where judgment is needed, and ship it to the cloud.
> Most of this work lives in private client repos. This repository explains **what I built, how it's architected, and what it changed**, without exposing proprietary code or client data.

**[Your Name]** · [LinkedIn](#) · [GitHub](https://github.com/stridetechx) · [Email](#) · Based in India · Open to remote

---

## What I do, mapped to the role

| The role asks for | Where I've done it |
|---|---|
| Connect various tools to automate workflows | [Amazon vendor automation](case-studies/01-amazon-vendor-order-automation.md) (Gmail → Gemini → DTDC / Shiprocket → warehouse confirmation), [Clipper](case-studies/02-clipper-ai-video-pipeline.md) (YouTube/Drive → Whisper → Claude → ffmpeg → Instagram Graph API), [Messenger](case-studies/06-realtime-messenger.md) (Postgres triggers → edge functions → APNs) |
| Build automations and AI agents | [Amazon vendor automation](case-studies/01-amazon-vendor-order-automation.md) (Gemini reads PO PDFs into forms), [Clipper](case-studies/02-clipper-ai-video-pipeline.md) (Claude structured-output clip editor), [Creative-suite MCP server](case-studies/03-creative-suite-mcp-server.md) (55 tools that let Claude edit video) |
| Deploy applications on cloud | Vercel (Next.js portal), Supabase (Postgres, RLS, edge functions), EAS + App Store, GitHub Pages, Oracle Cloud (in progress), Netlify ([add project](#project-index)) |
| Work directly with clients, own projects end to end | [Amazon vendor automation](case-studies/01-amazon-vendor-order-automation.md), [Global-mobility client portal](case-studies/04-client-portal-global-mobility.md) (scoping → costing → 20-day build plan → delivery), [Sports academy app](case-studies/05-sports-academy-app.md) (spreadsheets → app in ~3 weeks, submitted to the App Store) |
| *Big plus:* coding agents daily | Every project here was built with Claude Code as a daily driver. See [How I work](docs/how-i-work.md). |
| *Big plus:* own AI harness | [Creative-suite MCP server](case-studies/03-creative-suite-mcp-server.md): my own tool layer between Claude and Premiere Pro / After Effects |
| *Big plus:* ship side projects | [Clipper](case-studies/02-clipper-ai-video-pipeline.md), [Messenger](case-studies/06-realtime-messenger.md), a cricket scoring app, and an agency site |

---

## Project index

| # | Project | Type | AI / automation | Stack | Status |
|---|---|---|---|---|---|
| 01 | [PO Pilot: Amazon vendor order-to-cash automation](case-studies/01-amazon-vendor-order-automation.md) | Client (private) | Gmail scraping, Gemini PDF → form, auto-booked shipments | TanStack Start, Lovable Cloud (Postgres/RLS), Gemini 2.5 Flash, Gmail, DTDC, Shiprocket | Live since Apr 2026; 250+ orders; 15–25 min → 1–2 min per order |
| 02 | [Clipper — long video → Instagram Reels](case-studies/02-clipper-ai-video-pipeline.md) | Own product | Whisper + Claude agent, scheduled publishing | Python, FastAPI, ffmpeg, OpenCV, SQLite, Instagram Graph API | In development: pipeline + dashboard working locally |
| 03 | [Creative-suite MCP server](case-studies/03-creative-suite-mcp-server.md) | Own tool | MCP tool server for Claude (55 tools) | TypeScript, MCP SDK, WebSocket, UXP, AppleScript/ExtendScript | v0.5; edited a full YouTube video |
| 04 | [Global-mobility client portal](case-studies/04-client-portal-global-mobility.md) | Client (private) | 23-stage workflow engine; AI assistant in phase 3 | Next.js 16, Supabase, RLS, shadcn/ui, Vercel | In development: phase 1 built |
| 05 | [Sports academy app: attendance, fees and GST](case-studies/05-sports-academy-app.md) | Client (private) | Offline attendance, GST invoicing, data migration of 446 students | Expo / React Native, Supabase (RLS, server functions), expo-sqlite | In App Store review / Play closed test |
| 06 | [Realtime messenger with push and calls](case-studies/06-realtime-messenger.md) | Side project | Event-driven automation (DB triggers → push) | SwiftUI, Supabase Realtime, Edge Functions, pg_net, WebRTC, APNs | On TestFlight |
| — | *[Netlify project — add here]* | | | | |

Each case study follows the same structure: **Problem → Constraints → Architecture → AI integration → Deployment → Results → What I'd do next.** Template: [case-studies/_TEMPLATE.md](case-studies/_TEMPLATE.md).

---

## Stack I reach for

- **AI:** Claude API (structured outputs, tool use), MCP servers, Whisper, prompt design with schema-validated output, fallbacks when the model is unavailable
- **Automation glue:** Webhooks, Postgres triggers + `pg_net`, edge functions, cron/schedulers, official platform APIs (Instagram Graph, APNs, App Store Connect)
- **Backend:** Supabase (Postgres, RLS, RPCs, Realtime, Auth), FastAPI, Node/TypeScript
- **Frontend:** Next.js (App Router), React Native / Expo, SwiftUI
- **Deploy:** Vercel, Netlify, Supabase, EAS, GitHub Pages, Linux VMs (Oracle Cloud)

## Want to see the code?

Client code is under NDA, so it isn't here. I'm happy to:
- walk through the private repos on a screen share,
- do a live demo of Clipper or the MCP server,
- or pair on a small task so you can see how I work with coding agents.
