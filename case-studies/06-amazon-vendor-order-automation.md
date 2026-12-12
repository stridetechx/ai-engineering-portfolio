# 06 · PO Pilot: order-to-cash automation for an Amazon vendor

| | |
|---|---|
| **Client** | Amazon vendor supplying hygiene products and dispensers to Amazon fulfilment centres across Indian states. Name withheld. |
| **My role** | End to end: process discovery, system design, AI extraction, courier integrations, data model, delivery |
| **How it was built** | AI-assisted: UI generated and iterated with Lovable (React + TypeScript), integrations and workflow designed and wired by me |
| **Stack** | Lovable (React, TypeScript, Tailwind), [fill in: backend/database, e.g. Lovable Cloud / Supabase], Gmail API, Gemini, DTDC API, Shiprocket API |
| **Status** | Live, in daily use. 251 seller orders processed in FY26. |

## Problem
Amazon fulfilment centres in each state send the vendor purchase orders by email as PDFs. Before PO Pilot, every order went through the same manual steps:

1. Watch the inbox for new POs.
2. Open the PDF and re-type the header, the Amazon buying entity, its GSTIN and addresses, and every line item into a seller order.
3. Work out the rate and GST for each product for the current financial year.
4. Pick a courier by package size and book the shipment.
5. Email the warehouse to confirm.
6. Chase payment, with no clear view of what was invoiced, paid or overdue.

Each order has around 20 header fields plus line items. With orders coming from many state warehouses, mistakes in GSTINs, rates and due dates were easy to make and expensive to fix.

## What I built
PO Pilot, a custom web platform covering the whole order-to-cash flow. Modules: **Dashboard · Seller Orders · Gmail Inbox · Finance · Products · Buyers · Reports**.

| Step | Before | With PO Pilot |
|---|---|---|
| New PO arrives | Someone checks the inbox | Gmail is scraped automatically and new POs show up in the platform |
| Create seller order | Re-type the PDF by hand | **Upload SO PDF**: Gemini reads it and fills the whole form, then a person reviews it |
| Buyer details | Look up the state entity, GSTIN and address | Picked from a buyer master: one Amazon entity per state, with GSTIN, GST address and contacts |
| Pricing | Look up this year's rate and GST % | Products master with rates per financial year (FY25 / FY26 / FY27); one-click **Reprice all SOs** for a year |
| Shipment | Pick a courier, book on its site | DTDC or Shiprocket booked by API, chosen by package size |
| Confirmation | Write an email | Sent to the requesting warehouse automatically |
| Payments | Spreadsheet, if at all | Status flow New PO → Dispatched → Delivered → Invoiced → Paid / Overdue, plus a finance dashboard |

## Architecture
```mermaid
flowchart LR
  GM[Vendor's Gmail] -- Gmail API --> INBOX[Gmail Inbox module<br/>PO emails + PDFs]
  INBOX --> GEM[Gemini<br/>reads PO PDF]
  GEM --> SO[Seller-order form<br/>auto-filled, human reviews]
  BUY[(Buyers master<br/>state entity · GSTIN)] --> SO
  PRD[(Products master<br/>HSN · FY rates · GST %)] --> SO
  SO --> FLOW[Status flow<br/>New → Dispatched → Delivered → Invoiced → Paid / Overdue]
  FLOW --> SHIP{Package size}
  SHIP --> DTDC[DTDC API]
  SHIP --> SR[Shiprocket API]
  SHIP --> CONF[Auto-confirmation<br/>to Amazon warehouse]
  FLOW --> FIN[Finance dashboard<br/>revenue trend · receivables aging · collection ratio]
```

## AI integration
- **Where the model sits:** turning a PO PDF into a structured seller order. PO layouts vary by warehouse and some are scans, so fixed parsing rules break. A multimodal model doesn't.
- **What Gemini fills:** SO number and version, SO date, due date, payment terms, currency, supplier site ID, buyer state; the purchasing Amazon entity, GSTIN, ISD GSTIN, contact name and email, GST address; ship-to attention and address; Incoterms, ship method, ship via, freight; and line items (product, Amazon item number, UOM, line due date, quantity, rate, GST %).
- **Grounded in master data:** extracted values are matched against the buyer and product masters, so GSTINs, HSN codes and rates come from records the vendor controls, not only from what the model read.
- **Human in the loop:** everything lands in an editable form. Nothing becomes a seller order until someone clicks **Create SO**. The original PDF stays attached to the order for audit.
- **Escape hatch:** a "Non-Amazon / Custom SO" mode for orders that don't come from Amazon.

## Finance and reporting
- Revenue trend split into collected, pending and overdue
- Receivables aging in 0–30, 30–60, 60–90 and 90+ day buckets
- Top buyers by state warehouse
- Collection ratio
- Time filters for 1M, 3M, 6M, 12M or all

This turned "how much are we owed, and by which warehouse?" from a spreadsheet exercise into a single screen.

## Built with an AI app builder, on purpose
I used Lovable to build the UI quickly, then put my time into the parts that decide whether the system works for the business: the order lifecycle, the Gemini extraction contract, master-data validation, financial-year pricing, the Gmail and courier integrations, and the finance views. Shipping a working, client-specific tool in [fill in: N] days instead of months is the point of applied AI work.

## Results
- **251 seller orders** processed through the platform in FY26
- **17 SKUs** priced from one products master with per-year rates, instead of being looked up for every order
- **Order entry:** [fill in: ~X min re-typing] → [fill in: ~Y min review] per PO
- **Shipment booking and warehouse confirmation:** manual → automatic
- **Receivables:** overdue amounts per warehouse visible at a glance, aged into 30-day buckets

## What I'd do next
- Automated payment reminders for overdue invoices, driven by the aging buckets
- Reconcile against remittance emails to mark orders as paid automatically
- Track extraction accuracy (fields corrected by a person per PO) to know when review can get lighter
