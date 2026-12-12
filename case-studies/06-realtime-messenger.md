# 06 · Realtime messenger with push and video calls

| | |
|---|---|
| **Client** | Side project, a private messenger for a small group |
| **My role** | Solo |
| **Stack** | SwiftUI (iOS 17), supabase-swift, Supabase Realtime, Edge Functions, Postgres triggers + `pg_net`, Vault, APNs (alert + VoIP), WebRTC |
| **Status** | On TestFlight with real users |

## Why it's here
It's not an AI project. It's here because it's the clearest example of **event-driven automation across services**, which is the plumbing behind most business AI systems.

## Architecture
```mermaid
flowchart LR
  A[iOS app] -- insert message --> DB[(Postgres)]
  DB -- trigger messages_push --> NET[pg_net HTTP call<br/>secret from Vault]
  NET --> FN[notify edge function]
  FN --> APNS[APNs<br/>per-token sandbox/production]
  FN --> LOG[(push_log)]
  DB -- Realtime --> B[Other devices]
  A <-- WebRTC signalling via Realtime --> B
```

## What's interesting
- **Database as the event bus:** inserting a message or starting a call fires a trigger that calls an edge function over HTTP. The app never has to remember to notify.
- **Shared secret kept in Vault,** checked by the function, so only the database can trigger pushes.
- **Observability:** every APNs response is written to `push_log`. When pushes failed, the log showed `403 BadEnvironmentKeyInToken` within minutes: the key wasn't enabled for Production. Without the log that would have been guesswork.
- **Per-token environment routing** (sandbox vs production), registered through an RPC, so TestFlight and debug builds both get pushes.
- **Deliverability:** moved auth email off the built-in sender (2 emails/hour) to custom SMTP.

## Results
- Realtime chat, groups, push and 1:1 video calls shipped solo
- Push failures went from undiagnosable to found from one log query
