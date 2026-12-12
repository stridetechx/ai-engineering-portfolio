# 04 · Case-management portal for a global-mobility firm

> **🚧 In development.** Phase 1 is built and tested. Invoicing, analytics, the AI assistant and go-live are still ahead (see [Progress](#progress)).

| | |
|---|---|
| **Client** | Global mobility firm: immigration, visas, travel and relocation for large corporates. Name withheld. |
| **My role** | End to end: discovery from the client's own documents, scope and costing, data model, build, deployment |
| **Plan** | 20 development days in three phases |
| **Stack** | Next.js 16, shadcn/ui, Supabase (Postgres, row-level security, Storage) in the client's own account (Mumbai region), Vercel |

## Problem
The firm moves corporate employees abroad. Every move involves a visa, documents, travel, the assignment itself, the return home and closing out permits and accounts, and all of it was run through spreadsheets, email threads and WhatsApp follow-ups. Nobody could answer "where is this case, what's blocking it, and who owns the next step?" without asking around. Corporate clients wanted the same visibility.

## Before and after
| | Before | With the portal |
|---|---|---|
| Where a case lives | Spreadsheet rows, email threads, WhatsApp | One case record with its own reference number |
| Progress | Whoever remembers | A 23-stage timeline with the real date of every step |
| Documents | Email attachments | A checklist per service: awaiting upload → uploaded → verified |
| "Can we move to the next step?" | Judgment call | The portal blocks the step until the required proof is verified |
| Client visibility | Status calls and emails | Client HR sees their own company's cases (once sign-in is on) |
| Closing a case | Easy to forget a permit or bank account | Can't archive until every closure step is done or marked not required |

## Phases
| Phase | Days | Focus | Status |
|---|---|---|---|
| 1 | 1–7 | Services, case workflows, clients, documents, dashboard | ✅ Core built, extensions in progress |
| 2 | 8–14 | Invoicing and analytics | ⏳ Planned |
| 3 | 15–20 | AI assistant and go-live | ⏳ Planned |

## Who uses it
```mermaid
flowchart LR
  A[Admin and staff<br/>the firm's team] -->|see and manage everything| DB[(Cases · people · documents)]
  C[Client HR / mobility contact] -->|only their own company| DB
  E[Employee being moved] -->|only their own case| DB
```
These access rules are enforced **in the database** with row-level security, not just hidden in the UI. Sign-in is built but switched off while we build, so everyone currently works as staff.

## How a case flows
Opening a case is one form in four sections: **client and applicant** (the employee or one of their dependants, plus the service), **handling** (visa type, case worker, priority, target date), **assignment** (transfer type, home and host country, host entity, dates) and **requirements** (immigration, EOR, dependants, host entity, budget).

Seven assignment-type services (Business Visa, Employment Visa, Work Permit, Dependent Visa, International Assignment Management, EOR, Workforce Implant) run the full 23-stage lifecycle, taken from the firm's own data model:

```mermaid
flowchart TD
  subgraph S1[1 · Intake]
    A1[Logged] --> A2[Authorized by client] --> A3[Activated]
  end
  subgraph S2[2 · Documents]
    B1[Eligibility] --> B2[Pathway] --> B3[Document plan] --> B4[Documents submitted] --> B5[Documents verified]
  end
  subgraph S3[3 · Application]
    C1[Application prepared] --> C2[Authority submission] --> C3[Government review] --> C4{Outcome}
  end
  subgraph S4[4 · Travel]
    D1[Travel clearance] --> D2[Pre-departure] --> D3[Mobility ready] --> D4[Travel completed] --> D5[Arrival]
  end
  subgraph S5[5 · Assignment and closure]
    E1[Assignment active] --> E2[Extension assessment] --> E3[Repatriation planning] --> E4[Assignment completed] --> E5[Archived]
  end
  A3 --> B1
  B5 --> C1
  C4 -->|Approved| V[Visa granted] --> D1
  C4 -->|More documents| B3
  C4 -->|Refused| R[Reapply · Appeal · Close]
  D5 --> E1
```

The other 38 services use a simpler 9-stage flow.

### Rules the portal enforces
- **Proof before progress:** submission receipt, visa or permit copy, flight ticket and return ticket must be attached. "Documents verified" can't be reached until every required document is verified.
- **Real dates:** every stage move records when it actually happened, plus an optional note, so the timeline stays accurate even when it's updated late.
- **Skips stay visible:** steps that don't apply (say, all visa stages when no immigration is needed) are marked *not applicable* and shown as skipped, not hidden.
- **Statuses:** Open, On hold, Completed, Cancelled and Archived, each with its own tab.
- **Client-visible stages queue a notification** (the email and WhatsApp sending comes in a later section).

## Data model
```mermaid
erDiagram
  CLIENT ||--o{ PERSON : employs
  PERSON ||--o{ DEPENDENT : has
  CLIENT ||--o{ CASE : owns
  PERSON ||--o{ CASE : "applicant of"
  DEPENDENT ||--o{ CASE : "applicant of"
  ASSIGNMENT ||--o{ CASE : groups
  SERVICE ||--o{ CASE : "defines stages + checklist"
  CASE ||--o{ STAGE_EVENT : "timeline"
  CASE ||--o{ DOCUMENT : "checklist + proof"
  CASE ||--o{ SUPPORT_ITEM : "services + closure"
```
- **Assignments are their own records,** so an employee's visa and their spouse's dependant visa belong to the same move. Actual travel and end dates fill in from the case's progress.
- **45 services**, each with its own stage list, required-document checklist and target days (SLA).
- **Support and closure tracker:** every lifecycle case automatically gets support services (social security certificate, tax registration, insurance, flights, forex, accommodation, host bank account, payroll setup, school search…), vendor and attorney services when needed (apostille, police clearance, translation, medicals), and closure steps (permit cancellations, de-registration, bank closure, tax clearance). Each item tracks its own status wording, vendor, dates and notes.

## What's in the app today
- **Cases:** four-section intake form, timeline, stage controls with decisions, document checklist and stage proof, support and closure tracker, internal and client-visible notes
- **Clients and people:** companies (with GSTIN), employees with home, residence and passport countries, dependants with their own passport details and cases
- **Documents:** per-case checklist, extra documents per case, files in private storage
- **Dashboard and search:** open cases, cases waiting on documents, due soon or overdue, completed this month; one search across reference, person, dependant, client, visa type and country
- **One consistent page layout:** title, search, Add button, full-width list, Edit on each row, dialogs instead of forms that are always open

## Progress
| Area | Status |
|---|---|
| Phase 1 core: services, clients, cases, documents, dashboard | ✅ Built |
| 23-stage lifecycle, decisions, proof, skips | ✅ Built and tested |
| Intake, assignments, dependants, countries | ✅ Built and tested |
| Support services, vendor services, closure | ✅ Built and tested |
| Extension and repatriation flows | ⏳ Next |
| Email and WhatsApp alerts | ⏳ Not started |
| Employee and document pages | ⏳ Not started |
| Dashboard metrics from the data model | ⏳ Not started |
| Business-visa compliance, secondment, client requests | ⏳ Not started |
| Phase 2: invoicing and analytics | ⏳ Planned |
| Phase 3: AI assistant, sign-in on, go-live | ⏳ Planned |

## Planned AI layer (phase 3)
- **Document intake:** read uploaded passports and visas into the case record, with staff confirming
- **Case assistant:** answer "what's the status, what's blocking it?" over case data, limited to what the asking user's role is allowed to see
- **Drafting:** write the client update for a stage change, for staff to approve before it's sent

## How I ran it
1. **Discovery from the client's own material:** assignment documents, the workflow doc, intake sheets and their Excel data model. The 23 stages come straight from it.
2. **Scope and cost in writing,** split into 20 development days and three phases.
3. **Build in sections, each tested before the next.** The schema is versioned SQL migrations in the client's own Supabase account.
