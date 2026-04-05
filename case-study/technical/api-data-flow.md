# Aurora Industrial Systems — API Data Flow Architecture

> **Context:** Aurora runs a legacy cloud-based ERP with no native Ramp integration. Finance currently exports PO, invoice, and payment data manually. This document describes how Ramp's API enables programmatic data extraction and sync.

---

## Architecture Overview

```
┌──────────────────────┐                                      ┌──────────────────────┐
│                      │                                      │                      │
│   Aurora Legacy ERP  │                                      │      Ramp Platform   │
│                      │                                      │                      │
│  ┌────────────────┐  │         ┌────────────────────┐       │  ┌────────────────┐  │
│  │ General Ledger  │◄─┼────────┤                    ├───────┼──┤ Transactions   │  │
│  ├────────────────┤  │         │                    │       │  ├────────────────┤  │
│  │ Accounts       │◄─┼────────┤   Integration      │       │  │ Bills          │  │
│  │ Payable        │  │         │   Middleware       ├───────┼──┤ (Invoices)     │  │
│  ├────────────────┤  │         │                    │       │  ├────────────────┤  │
│  │ Vendor Master  │──┼────────►│  • OAuth 2.0 Auth  │       │  │ Purchase       │  │
│  ├────────────────┤  │         │  • Data Transform  ├───────┼──┤ Orders         │  │
│  │ Chart of       │──┼────────►│  • Error Handling  │       │  ├────────────────┤  │
│  │ Accounts       │  │         │  • Retry Logic     │◄──────┼──┤ Vendors        │  │
│  ├────────────────┤  │         │  • Audit Logging   │       │  ├────────────────┤  │
│  │ Reporting      │◄─┼────────┤                    ├───────┼──┤ GL Accounts    │  │
│  └────────────────┘  │         └────────┬───────────┘       │  ├────────────────┤  │
│                      │                  │                   │  │ Payments       │  │
└──────────────────────┘                  │                   │  └────────────────┘  │
                                          │                   │                      │
                                 ┌────────▼───────────┐       │  ┌────────────────┐  │
                                 │    Webhooks         │◄──────┼──┤ Event System   │  │
                                 │  (Real-time push)   │       │  └────────────────┘  │
                                 └────────────────────┘       └──────────────────────┘
```

---

## Data Flow Direction

### OUT of Ramp → Into ERP (Read Operations)

| Data Type | API Endpoint | What It Contains | Sync Frequency |
|---|---|---|---|
| **Card Transactions** | `GET /developer/v1/transactions` | Merchant, amount, category, GL coding, receipt links, cardholder | Near real-time (webhook) + daily batch |
| **Bills (Invoices)** | `GET /developer/v1/bills` | Vendor, line items, GL coding, payment method, PO reference, status | On status change (webhook) |
| **Bill Payments** | Via bill object (payment fields) | Payment method (ACH/wire/check/card), status, settlement date | On payment execution |
| **Purchase Orders** | `GET /developer/v1/purchase-orders` | Vendor, line items, amounts, status, approval chain | On PO creation/update |
| **Vendor Updates** | `GET /developer/v1/vendors` | Contact info, bank details, payment terms, tax ID | On change |
| **Reimbursements** | `GET /developer/v1/reimbursements` | Employee, amount, category, GL coding | On approval/payment |

### INTO Ramp ← From ERP (Write Operations)

| Data Type | API Endpoint | What It Contains | When |
|---|---|---|---|
| **GL Accounts** | `POST /developer/v1/accounting/gl-accounts` | Account number, name, type, currency, status | Initial setup + periodic sync |
| **Vendor Master** | `POST /developer/v1/vendors` | Legal name, bank info, address, payment terms, tax ID | On new vendor creation |
| **Departments/Cost Centers** | Via GL account structure | Dimension mapping for coding | Initial setup |
| **Sync Confirmations** | `POST /developer/v1/accounting/syncs` | Confirmation that data was received and posted to ERP | After each sync cycle |

### Batch Capabilities

- GL accounts: Upload up to **500 per request** (all-or-nothing validation)
- Vendors: Batch creation supported
- Sync records: **5,000+ per operation**

---

## Authentication & Security

```
┌─────────────┐     Client Credentials     ┌─────────────┐
│  Middleware  │ ──────────────────────────► │  Ramp OAuth  │
│  Service     │ ◄────── Access Token ────── │  Server      │
│              │                             │              │
│  Stores:     │     Bearer Token Header     │  Validates:  │
│  • client_id │ ──────────────────────────► │  • Scopes    │
│  • secret    │ ◄────── API Response ────── │  • Rate      │
│  • tokens    │                             │  • Permissions│
└─────────────┘                             └─────────────┘
```

**Model:** OAuth 2.0 — Client Credentials flow (server-to-server, no user interaction)

**How it works:**
1. Register application in Ramp Developer Portal
2. Receive `client_id` and `client_secret`
3. Exchange credentials for access token
4. Include token as `Bearer` header on all API requests

**Token lifecycle:**
- Access tokens last **10 days**
- Refresh tokens supported for uninterrupted operation
- Only Admin or Business Owner roles can authorize applications

**Scopes (request only what you need):**
| Scope | Purpose |
|---|---|
| `transactions:read` | Pull card spend data |
| `bills:read` | Pull invoice/bill data |
| `accounting:read` | Read GL accounts |
| `accounting:write` | Push GL accounts, confirm syncs |
| `bank_accounts:read` | Bank account information |
| `audit_logs:read` | Compliance and audit trail |

**Security best practices:**
- Store credentials in a secrets manager (not in code)
- Rotate client secrets periodically
- Use minimum required scopes
- Verify webhook signatures (HMAC-SHA256)

---

## Real-Time Sync: Webhooks

```
Ramp Event ──► Webhook POST ──► Middleware ──► Transform ──► ERP
                  │
                  ├── bills.created
                  ├── bills.updated
                  ├── bills.paid
                  ├── transactions.cleared
                  ├── purchase_orders.created
                  └── transactions.sync_requested
```

**Webhook requirements:**
- HTTPS endpoint, publicly accessible
- Must return 2xx within **10 seconds**
- Handles POST with challenge verification on setup

**Payload includes:**
- Unique event ID (persists across retries for idempotency)
- Event type + timestamp (ISO 8601)
- Business ID + Resource ID
- HMAC-SHA256 signature for verification

**Reliability:**
- Failed deliveries (429, 5xx): up to **10 retries** with exponential backoff
- Same event ID across retries enables deduplication
- Events may arrive out-of-order — use timestamps to sequence

**Recommendation for Aurora:** Hybrid approach — webhooks for real-time updates + scheduled polling as failover. Ramp notes that "missed events during extended downtime may not be recoverable."

---

## Accounting Sync Pattern (Recommended)

Ramp provides a purpose-built sync workflow:

```
Step 1: Enable sync button in Ramp UI
         └── transaction_sync_button_enabled = true

Step 2: Subscribe to webhook
         └── transactions.sync_requested

Step 3: User clicks "Sync" in Ramp
         └── Webhook fires to middleware

Step 4: Middleware fetches items
         └── GET /transactions?status=requested_to_sync

Step 5: Middleware transforms + posts to ERP

Step 6: Middleware confirms sync to Ramp
         └── POST /accounting/syncs (within 5-minute window)

Step 7: Ramp UI updates with success/failure counts
```

**Critical constraint:** Must respond within **5-minute window** or sync automatically fails.

**Alternative:** Scheduled polling — query endpoints with date filters on a cron schedule (e.g., every 15 minutes). Less real-time but simpler to implement.

---

## Middleware Options

| Option | Best For | Pros | Cons |
|---|---|---|---|
| **Custom service** (Python/Node) | Teams with dev capacity | Full control, no per-transaction costs, custom logic | Must build and maintain |
| **iPaaS** (Workato, Tray.io, Celigo) | Teams without dev capacity | Visual builder, pre-built connectors, managed infrastructure | Per-transaction pricing, less customization |
| **Ramp Partner** | When specialist help needed | Expertise in Ramp + ERP, faster time to value | External dependency, cost |

**Recommendation for Aurora:** Depends on discovery question about IT capacity.
- If they have 1-2 developers → custom lightweight service (Python + cron + webhook receiver)
- If IT is infrastructure-only → iPaaS like Workato or Celigo with pre-built Ramp connector
- Either way → start with read-only polling, add webhooks in phase 2

---

## Rate Limits & Performance

| Constraint | Value |
|---|---|
| Rate limit | **200 requests per 10-second window** per source IP |
| Timeout | 60 seconds per request (504 if exceeded) |
| Pagination | Cursor-based, 2-100 items per page (default 20) |
| Exceeded response | 429 Too Many Requests |

**For Aurora's volume (500-700 invoices/month):**
- ~25 invoices/business day → well within rate limits
- Daily batch sync: ~5-10 API calls (list bills, list transactions, post sync)
- Even hourly polling is feasible without hitting limits

---

## Implementation Phases

### Phase 1: Read-Only Foundation (Week 1-2)
- Set up OAuth credentials and middleware skeleton
- Push Chart of Accounts and vendor master into Ramp (`POST /gl-accounts`, `POST /vendors`)
- Pull transaction data daily (`GET /transactions`) → post to ERP GL
- Pull bill data on status change (`GET /bills`) → post to ERP AP

### Phase 2: Real-Time + Bidirectional (Week 3-4)
- Enable webhooks for `bills.*` and `transactions.cleared`
- Implement sync button pattern for user-triggered exports
- Add vendor bidirectional sync (new vendors in either system flow to both)
- Add PO data extraction (`GET /purchase-orders`)

### Phase 3: Optimization (Week 5+)
- Custom Records API for ERP-specific identifiers on Ramp objects
- Exception handling and alerting for failed syncs
- Audit log integration for compliance (`GET /audit-logs`)
- Dashboard for sync health monitoring

---

## Talking Points for Head of IT

**"How reliable is this?"**
→ Webhooks with retry logic + polling failover. Event IDs enable deduplication. Audit logs track everything.

**"Who builds and maintains this?"**
→ Depends on your team. Custom service gives you control; iPaaS is lower maintenance. Either way, Ramp provides a sandbox for testing before production.

**"What happens if the sync breaks?"**
→ Polling catches anything webhooks miss. The sync button pattern gives your team manual control. 5-minute timeout prevents stale data. All failures are logged.

**"How do we handle our legacy ERP's data format?"**
→ The middleware layer handles transformation. Ramp's API returns clean JSON. You transform to whatever your ERP expects (CSV, XML, direct DB write).

**"What about security?"**
→ OAuth 2.0 with scoped permissions. Only Admin/Business Owner can authorize. Webhook signatures verified via HMAC-SHA256. All communication over HTTPS.

**"Can we test this without touching production?"**
→ Yes. Ramp provides a full sandbox environment (`demo-api.ramp.com`) with test data. You build and test in sandbox, then flip to production endpoints.
