# 05 · Sports academy app: attendance, fees and GST in one place

> **🚧 Not live yet.** iOS 1.0 is in App Store review and Android is in a Play Store closed test. The academy's real students are loaded; staff and parents haven't been onboarded yet.

| | |
|---|---|
| **Client** | Football and cricket academy with multiple centres. Name withheld. |
| **My role** | End to end: data migration, app, backend, store submission |
| **Timeline** | Started 14 Nov 2026 → submitted to Apple 5 Dec 2026 (~3 weeks) |
| **Stack** | Expo SDK 58 / React Native, Expo Router, TypeScript · Supabase (Postgres with row-level security, server functions, Auth, Storage, Edge Functions) · expo-sqlite for offline · jsPDF for invoices and reports |
| **Scale today** | 2 real centres · 15 batches · 446 students imported from the academy's spreadsheets |

## Problem
The academy ran on Excel sheets: student lists and fee records spread across several files. Attendance, fee follow-ups and GST invoices were all manual, and parents had no view of their child's sessions, attendance or dues.

## The app, by role

<table>
<tr>
<td align="center" width="25%"><img src="assets/academy-04-coach-attendance.jpg" width="200"><br><b>Coach</b><br>Attendance at the ground, works offline</td>
<td align="center" width="25%"><img src="assets/academy-03-parent-fees.jpg" width="200"><br><b>Parent</b><br>Report a payment, get a GST invoice</td>
<td align="center" width="25%"><img src="assets/academy-06-admin-fees.jpg" width="200"><br><b>Branch admin</b><br>Approve UPI, cash and bank payments</td>
<td align="center" width="25%"><img src="assets/academy-07-superadmin-reports.jpg" width="200"><br><b>Super admin</b><br>Revenue, GST and dues reports</td>
</tr>
</table>

*Screenshots use preview-mode sample data, not real children.*

| Role | Sees | Does |
|---|---|---|
| Super admin | All centres | Revenue, GST and dues reports; centre billing details; invites staff |
| Branch admin | Their centres | Everything a coach does, plus students, fees, join requests and data fixes |
| Coach | Their batches | Sessions and attendance. **Never** sees fees, parent contacts or medical notes. |
| Parent | Their own children | Sessions, attendance and fees; reports payments with a receipt; downloads invoices |

## How fees work
```mermaid
flowchart LR
  A[Centre fee chart<br/>Weekend · Weekdays · Full week] --> B[Student plan<br/>monthly → yearly]
  B --> C[Monthly instalments<br/>GST included or +18%]
  C --> D[Parent pays outside the app<br/>UPI · cash · bank]
  D --> E[Parent taps 'I've paid'<br/>reference + receipt photo]
  E --> F{Admin approves}
  F -->|GST payment| G[Tax invoice<br/>numbered per centre per financial year]
  F -->|Non-GST| H[Marked paid, no invoice]
```
- GST is either built into the chart price or added at 18% (CGST 9% + SGST 9%) on a negotiated amount.
- Receipts are stored privately. Every fee change goes through checked server functions, never direct table writes.
- **Invoice numbers are legally safe:** sequential per centre per April–March year, and never reused, even if a payment is undone.

## How offline attendance works
Grounds have patchy signal, so attendance can't depend on a connection.
```mermaid
flowchart LR
  A[App caches next 14 days<br/>sessions · batches · rosters] --> B[Coach taps P / A]
  B --> C[(Saved on phone<br/>marked 'not sent')]
  C -->|online| D[Sent to server]
  C -->|offline| E[Queued, counter shows how many]
  E -->|connection back| D
  F[Fresh data from server] -.never overwrites unsent marks.-> C
```

## Migrating the academy's data
The academy's records were three Excel sheets.
1. **Clean:** Python (openpyxl) merged them into one master list (JSON + XLSX), and reportlab produced a branded PDF so the academy could check it.
2. **Import:** a Node script wrote it to Supabase. It's a dry run by default, safe to re-run, and matches students to batches.
3. **Result:** 597 records → 456 active → **446 imported** (12 skipped with no sport recorded; 141 who had left were excluded).
4. **Fix the rest in the app:** a *data rectification* screen lists students with missing or doubtful details (date of birth, gender, phone, parent, batch, package, fee plan). Admins filter, search and fix each one in place.

Decisions that mattered:
- Excel dates that could be read either way round (day/month) were **flagged for a person to confirm**, not guessed.
- Phone numbers were normalised; students in both sports were split into two records.
- **Fee plans were deliberately not auto-created,** because that would have billed families for months they'd already paid.

## Security and access
- Database rules decide every read: super admin (all), branch admin (assigned centres), coach (assigned batches), parent (linked children).
- A database trigger stops anyone changing their own role.
- Admins invite coaches and parents through an edge function, limited to their own centres. Parents can also sign up, pick a centre and wait for approval on the **Requests** screen, so only real families see children's data.
- Parents sign in with their mobile number (backed by a hidden stand-in email address).
- **38 automated database tests** cover these rules.
- **App Review safety:** Apple's reviewer gets a super admin account boxed into two demo centres, so it can explore everything without ever seeing real children.

## Hard problems solved
| Problem | Solution |
|---|---|
| Offline marks vs fresh server data | An unsent mark always wins; server refreshes never overwrite it |
| Legal GST invoice numbering | Per centre, per financial year, never reused after an undo |
| Messy spreadsheets | Ambiguous dates flagged for review, phones normalised, dual-sport students split, no auto-billing of paid months |
| Reviewers seeing real children | Reviewer accounts boxed into demo centres |
| Pop-up alerts don't appear in browsers (admins also use the web version) | A custom dialog on web |

## Built from a template
I started from a reusable academy-app template I'd built for an earlier academy (four roles, offline attendance, preview mode). New work for this client: fees, GST and invoices, packages and batches, drop-in attendance, weekly session series, the data import, rectification, approvals and the reviewer demo centres. That reuse is how it went from start to App Store submission in about three weeks.

## Status
| | |
|---|---|
| iOS | 1.0.0 submitted for App Store review, 5 Dec 2026 |
| Android | Play Store closed test approved, 6 Dec 2026; production after 12 testers × 14 days |
| Data | 2 centres, 15 batches, 446 students loaded |
| Usage | Staff and parent onboarding next; no results to report yet |

## What's next
- Onboard coaches and parents at both centres
- Online payments through a payment gateway (v2), replacing "I've paid" plus manual approval
- Measure before/after: time to take attendance, days to collect fees, overdue amounts
