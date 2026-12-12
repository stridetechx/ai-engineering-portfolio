# 04 · Operations portal for a global-mobility firm

| | |
|---|---|
| **Client** | Global mobility services firm (immigration, visas, relocation, employer-of-record) serving large corporates. Name withheld under NDA. |
| **My role** | End to end: discovery, scope and cost documents, data model, build, deployment |
| **Timeline** | 20 development days in three phases |
| **Stack** | Next.js 16 (App Router, Cache Components), Supabase (Postgres, RLS, RPCs), shadcn/ui, Vercel |
| **Status** | Phase 1 delivered; phase 2 (invoicing + analytics) in progress; phase 3 adds the AI layer |

## Problem
The firm ran every employee relocation (visa, work permit, dependants, registration, extensions, repatriation) through spreadsheets, email and a workflow Word document. Nobody could answer "where is this case, who owns the next step, what's blocking it" without asking someone. Corporate clients wanted the same visibility.

## Constraints
- **Sensitive personal data** (passports, family details) for employees of large corporates, so access control had to live in the database, not just the UI.
- **Their process, not mine.** The lifecycle had to match the firm's own data model and workflow docs exactly.
- **Fixed budget and timeline,** which I scoped and costed up front.

## How I ran it
1. **Discovery:** worked from the client's assignment documents, workflow doc, intake sheets and Excel data model.
2. **Scope + cost:** wrote a scope document and a cost document and split the work into 20 development days across three phases.
3. **Build in phases,** each ending in a demo:
   - Phase 1 (days 1–7): services catalog, case workflows, documents, clients
   - Phase 2 (days 8–14): invoicing and analytics
   - Phase 3 (days 15–20): AI features and go-live

## Architecture
```mermaid
flowchart LR
  U[Staff · Client HR · Employee] --> N[Next.js 16 on Vercel<br/>server components + server actions]
  N --> SB[(Supabase Postgres)]
  SB --- RLS[Row-level security<br/>admin · staff · client · employee]
  SB --- RPC[move_case_stage RPC<br/>validated stage transitions]
  SB --- ST[Storage: case documents]
```

- **Data model:** a 45-service catalog. Seven core immigration/mobility services run a 23-stage master lifecycle taken from the client's own model; the rest use a 9-stage flow. Cases carry assignments, dependants and intake fields.
- **State changes go through one RPC** (`move_case_stage`), so each transition is validated and audited in one place instead of trusted from the browser.
- **Security in the database:** four roles enforced with Postgres RLS. A client's HR team only sees its own employees' cases, and an employee only sees their own.
- **Schema as code:** versioned SQL migrations, reviewed before every push.

## AI integration (phase 3, scoped)
- **Document intake:** extract fields from uploaded passports and visa documents into the case record, with a staff confirmation step.
- **Case assistant:** answer "what's the status / what's blocking" questions over case data, limited by the same RLS role as the user asking.
- **Next-step suggestions:** draft the client email for a stage change for staff to approve.

## Deployment
Vercel for the app, Supabase (Mumbai region, for data residency and latency) for database, auth and storage. Environment-based config; migrations applied through the Supabase CLI.

## Results (so far)
- Replaced spreadsheet + email tracking with one system of record for [fill in: number] active cases
- 6 schema migrations, 45 services and a 23-stage lifecycle modelled from the client's own documents
- Phase 1 delivered on the planned day count
- [fill in after go-live: e.g. time to answer a status query, cases per coordinator]

## What I'd do next
Event-driven notifications (stage change → email/WhatsApp to the client's HR contact) using database triggers, the same pattern as in [case study 06](06-realtime-messenger.md).
