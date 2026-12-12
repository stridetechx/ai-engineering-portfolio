# 06 · PO Pilot: order-to-cash automation for an Amazon vendor

| | |
|---|---|
| **Client** | Amazon vendor supplying hygiene products and dispensers to Amazon fulfilment centres across Indian states. Name withheld. |
| **My role** | End to end: process discovery, data model, AI extraction, Gmail and courier integrations, delivery |
| **How it was built** | AI-assisted, with Lovable's agent: designed, built and deployed in **under two weeks** (vs. a typical 2–3 month agency build) |
| **Stack** | TanStack Start (React + TypeScript, Vite) on edge workers · Lovable Cloud (Postgres with row-level security, Auth, Storage) · Gemini 2.5 Flash · Gmail API · DTDC API · Shiprocket API |
| **Status** | Live in production since April 2026 · 250+ orders · used daily by a 2–5 person team |

![Before and after: six manual steps (15–25 min per order) became an automated, mostly one-click flow (1–2 min per order)](assets/po-pilot-before-after.svg)

*Hours saved is worked out from the per-order times across 250+ orders: (15−2) to (25−1) minutes × 250.*

## Problem
Amazon fulfilment centres in each state email the vendor purchase orders as PDFs. Every order meant:

1. Spotting the PO in the inbox
2. Reading the PDF and re-typing the header, Amazon entity, GSTIN, addresses and every line item into a spreadsheet
3. Calculating GST by hand
4. Opening a courier portal and re-typing the addresses to book a shipment
5. Writing a confirmation email to the warehouse
6. Chasing payment, with no clear view of what was invoiced, delivered or overdue

That took **15–25 minutes per order**. GST maths, duplicate POs and missed payments were constant risks.

## What I built
PO Pilot, a custom web platform covering the whole flow from purchase order to payment. Modules: **Dashboard · Seller Orders · Gmail Inbox · Finance · Products · Buyers · Reports**.

| Step | Before | With PO Pilot |
|---|---|---|
| New PO arrives | Someone watches the inbox | **Sync now** pulls labelled PO emails and turns each one into a draft order |
| Create the seller order | Re-type the PDF | Gemini reads the PDF and fills the whole form; the team reviews and confirms |
| Buyer and pricing | Look up the GSTIN, rate and GST % | Taken from the buyer list (one Amazon entity per state) and the product list with per-year rates (FY25–FY27), with one-click **Reprice all SOs** |
| Invoice | Spreadsheet | Generated PDF invoice, or an uploaded invoice from the client's accounting system |
| Shipment | Courier portal | DTDC or Shiprocket booked from the order screen; AWB and label PDF saved straight back |
| Confirmation | Write an email | **Send confirmation email** replies in the original Gmail thread |
| Payments | Spreadsheet, if at all | Invoiced → Dispatched → Delivered → Paid, with overdue alerts and a finance dashboard |

**Result: 15–25 minutes → 1–2 minutes per order.**

## Architecture
```mermaid
flowchart LR
  GM[Client's Gmail<br/>label: AmazonPO] -- OAuth connector --> SYNC[Sync server function<br/>≤5 emails per run · dedupe]
  SYNC --> PDFS[(source_pdfs bucket)]
  SYNC --> GEM[Gemini 2.5 Flash<br/>PDF + product catalog]
  GEM --> FORM[Draft seller order<br/>every field editable · amber alerts]
  CAT[(Products · Buyers<br/>FY rates · GSTIN)] --> GEM
  CAT --> FORM
  FORM --> SO[(Seller orders · RLS)]
  SO --> INV[Invoices<br/>generated or uploaded · one per partial shipment]
  INV --> SHIP{Shipping modal<br/>weight · dimensions · pieces}
  SHIP --> DTDC[DTDC API<br/>B2B · heavy · priority]
  SHIP --> SR[Shiprocket API<br/>standard parcels]
  DTDC --> AWB[AWB + label PDF saved]
  SR --> AWB
  AWB --> MAIL[Threaded reply<br/>in original Gmail thread]
  SO --> FIN[Finance + Reports<br/>aging · MTD/QTD/YTD · CSV]
```

- **Full-stack TypeScript:** TanStack Start server functions do all the privileged work (Gmail, Gemini, couriers), and every one checks the signed-in user first. The browser only talks to the database through row-level security.
- **Files stay private:** source PDFs and invoices sit in private storage buckets and are only served through short-lived signed URLs.
- **Built for edge limits:** the sync handles at most 5 emails per run so each request finishes inside the edge time limit. Running it again picks up the rest.

## AI integration
- **Model:** Gemini 2.5 Flash, called through Lovable's AI gateway with the PDF itself as input (not OCR text).
- **Catalog in the prompt:** the current product catalog goes into the request with the PDF, so the model maps Amazon's descriptions to the vendor's own SKUs, rates and GST rates instead of inventing values.
- **What it fills:** PO number and version, PO date, due date, payment terms, currency, supplier site ID, buyer state; the Amazon entity, GSTIN, contact and GST address; ship-to address; logistics terms; and every line item (product, Amazon item number, UOM, line due date, quantity, rate, GST %).
- **When it's unsure:** if the PDF names a SKU or buyer that isn't on file, an amber banner appears with **Add to catalog / Add buyer** buttons pre-filled with what the model read. New master data is added in one click, never guessed.
- **Human in the loop:** every field stays editable, and nothing becomes an order until someone confirms it.
- **Accuracy:** above 95% on standard recurring POs (team estimate). Corrections come almost only from new SKUs, new warehouse entities, or POs split across several delivery slots.

## Hard problems I solved
| Problem | Solution |
|---|---|
| **Importing 250+ historical orders without duplicates.** Scanned PO numbers had OCR mix-ups like `17-` vs `I7-` and `90-` vs `9O-`. | Dedupe on the numeric suffix, so the same PO matches whatever the prefix was misread as. The same check guards every new sync. |
| **Partial dispatches.** One Amazon PO often ships in several trucks. | Tabbed multi-invoice orders: each partial shipment has its own invoice, AWB and carrier. Invoices can be generated or uploaded from the client's accounting software. |
| **Confirmations getting lost** in busy warehouse inboxes | Replies are sent with `In-Reply-To` / `References` headers taken from the original email, so the confirmation lands in the same thread as the PO |
| **Inconsistent courier responses** | DTDC responses normalised into one shape, label PDFs streamed back from either carrier, and the team can switch carriers from the same modal if one fails |

## Integrations
| System | Role |
|---|---|
| Gmail (OAuth connector) | Finds unread emails labelled `AmazonPO`, pulls PDF attachments, marks them read, sends threaded confirmations |
| Gemini 2.5 Flash | Reads the PO PDF into a structured seller order, matched against the catalog |
| DTDC API | B2B, heavier and priority consignments: booking, AWB, label, live tracking |
| Shiprocket API | Standard parcels across aggregated carriers (Delhivery, Bluedart, …) from a preset pickup location |

## Who uses it
| Role | Daily work in PO Pilot |
|---|---|
| Warehouse and dispatch | Sync Gmail, review AI drafts, book shipments, print labels |
| Finance and billing | Generate or attach invoices, track payments, reconcile Amazon GRNs |
| Admin / management | Set yearly product rates, approve new buyers and SKUs, review the finance dashboards |

## Results
- **15–25 min → 1–2 min** per order
- **250+ orders** run through the platform since April 2026
- **No GST or billing errors** reported since launch: rates and tax come from the product list, not hand calculation
- **No duplicate orders:** automatic dedupe at sync and on historical import
- **Same-day dispatch:** AWB and label generated from the order screen, with no courier-portal step
- **Receivables visible at a glance:** aging buckets, overdue alerts, MTD/QTD/YTD revenue, 12-month trend, CSV export
- **Under two weeks** from start to production

## Built with an AI app builder, on purpose
I built PO Pilot with Lovable's agent. The tool did the typing; I did the parts that decide whether the system works for the business: mapping the vendor's real process, designing the order lifecycle, setting up the Gemini extraction against the catalog, the dedupe logic, the multi-invoice model, the Gmail threading and the courier integrations. Shipping a production system for a paying client in under two weeks is what applied AI engineering looks like.

## What I'd do next
- **Automatic sync:** a scheduled job or Gmail push notifications instead of the Sync now button
- **Courier status by webhook,** so delivery updates on its own instead of on request
- **Payment reminders** driven by the aging buckets, and automatic matching of remittance emails to mark orders paid
- **Track how many fields people correct** on each order, to measure extraction accuracy instead of estimating it
