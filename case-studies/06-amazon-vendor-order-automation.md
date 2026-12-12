# 06 · Order-to-shipment automation for an Amazon vendor

| | |
|---|---|
| **Client** | Amazon vendor supplying inventory to Amazon warehouses. Name withheld. |
| **My role** | [fill in: e.g. solo, end to end: discovery, build, integrations, deployment] |
| **Stack** | Gmail API, Gemini (PDF extraction), DTDC API, Shiprocket API, [fill in: frontend / backend / database / hosting] |
| **Status** | [fill in: live in daily use since …] |

## Problem
Amazon warehouses send the vendor purchase orders by email, as PDF attachments. Someone on the team had to watch the inbox, open each PDF, re-type the details into a seller order, pick a courier, book the shipment and email the warehouse to confirm. Every step was manual, slow and easy to get wrong, and the work grew with order volume.

## What I built
A custom web platform that runs the whole flow from inbox to shipment:

1. **Inbox scraping:** the system reads the vendor's Google mailbox, finds incoming purchase orders and lists them in the platform automatically.
2. **AI form-filling:** the purchase-order PDF goes to a Gemini model, which reads it and fills in the seller-order form inside the platform. The team reviews and confirms instead of typing.
3. **Order tracking:** a custom status flow follows each order from PO received to delivered.
4. **Automatic shipments:** DTDC and Shiprocket are both connected. Shipments are generated automatically based on the package size.
5. **Automatic confirmation:** the requesting Amazon warehouse gets a confirmation without anyone writing it.

## Architecture
```mermaid
flowchart LR
  GM[Vendor's Gmail inbox] -- Gmail API --> ING[PO scraper]
  ING --> LIST[(Orders list)]
  LIST --> PDF[PO PDF]
  PDF --> GEM[Gemini<br/>reads the PDF]
  GEM --> FORM[Seller-order form<br/>auto-filled, human confirms]
  FORM --> TRK[Order tracking flow]
  TRK --> SHIP{Package size}
  SHIP --> DTDC[DTDC API]
  SHIP --> SR[Shiprocket API]
  DTDC --> CONF[Auto-confirmation<br/>to Amazon warehouse]
  SR --> CONF
```

## AI integration
- **Where the model sits:** turning an unstructured PO PDF into structured seller-order fields. Layouts vary and some POs are scans, so fixed parsing rules break. A vision-capable model doesn't.
- **Output contract:** [fill in: the fields Gemini returns, e.g. PO number, warehouse code, SKUs/ASINs, quantities, prices, delivery window]
- **Human in the loop:** extracted values land in an editable form. A person confirms before the seller order is created and before anything ships.
- **Failure handling:** [fill in: what happens on a low-confidence or failed extraction, e.g. flagged for manual entry]

## Integrations
| System | What it does here |
|---|---|
| Gmail API | Finds and pulls purchase-order emails and their PDF attachments |
| Gemini | Reads each PO PDF and fills the seller-order form |
| DTDC API | Books shipments |
| Shiprocket API | Books shipments |
| [fill in: email provider] | Sends the confirmation to the requesting warehouse |

Courier choice: [fill in: the rule, e.g. "parcels under X kg go via Shiprocket, heavier loads via DTDC"].

## Deployment
[fill in: hosting, how the inbox is polled (cron / Gmail push), how Google OAuth and courier API keys are stored]

## Results
- **Time per purchase order:** [fill in: ~X min manual] → [fill in: ~Y min review]
- **POs handled per month:** [fill in]
- **Data-entry errors:** [fill in: before → after]
- **Steps removed from the team's day:** inbox watching, PDF re-typing, courier booking, confirmation emails

## What I'd do next
- Reconcile POs against Amazon's vendor portal automatically, so mismatches show up before shipping.
- [fill in]
