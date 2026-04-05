# Aurora Industrial Systems — Procure-to-Pay Solution Design

> **Purpose:** This document maps Aurora's desired future-state P2P workflow to Ramp capabilities. It serves as the backbone for the 30-35 minute demonstration.

---

## Narrative Spine

The full workflow tells one connected story:

```
REQUEST → APPROVE → FULFILL (Card or PO) → RECEIVE → INVOICE → MATCH → PAY → EXPORT → REPORT
```

Every segment connects back to Aurora's four goals:
1. **Predictability** — Know what's coming before money leaves
2. **Budget Accountability** — Department heads own their spend
3. **AP Workload Reduction** — Automate the 500-700 invoice grind
4. **Expansion Readiness** — Build for Canada without rearchitecting

---

## Current State → Future State

| Stage | Today (Broken) | Tomorrow (Ramp) |
|---|---|---|
| **Request** | Email or Google Form, varies by department | Structured intake program with custom fields |
| **Approve** | Email chain, sometimes after purchase | Automated routing by amount, department, category |
| **Fulfill** | Manager card (uncontrolled) or nothing | Virtual P-Card with limits OR formal PO |
| **Receive** | No tracking | Receipt confirmation linked to PO |
| **Invoice** | AP gets invoice cold, manually codes | AI-powered ingestion, auto-coding, approval routing |
| **Match** | Email PDF attached as backup | 3-way match: PO ↔ Receipt ↔ Invoice |
| **Pay** | ACH/wire (in-house), manual CAD reconciliation | Multi-currency payment execution with auto-reconciliation |
| **Export** | Manual file export to ERP | API-driven sync (webhook + polling) |
| **Report** | Spreadsheet budgets, rearview only | Real-time dashboards, committed spend visibility |

---

## Episode 1: Structured Intake (5-7 min)

### The Problem
Employees submit spend requests through email or Google Forms. Approval routing varies by department. Finance is often informed after purchases have already occurred. There's no centralized system to track what's approved, committed, or pending.

### The Ramp Solution: Procurement Intake Programs

**What to show:**
- Create/show an intake program configured for Aurora
- Custom request fields: vendor name, amount, category (software/equipment/services), department, business justification
- Approval routing rules:
  - Under $1K → manager auto-approve
  - $1K-$10K → manager + Controller
  - Over $10K → manager + Controller + CFO
- Request dashboard: pending, approved, rejected — all in one view

**Key talking points:**
- "Every dollar is requested before it's spent — this is where predictability starts."
- "Department heads can see their team's requests in real-time. No more surprises at month-end."
- "Michael, you told me finance often finds out after purchases happen. This flips that — finance sees every request before a dollar moves."

**Flexibility highlight:**
- Different intake forms per spend category (software vs equipment vs services)
- Customizable fields per program
- Mobile-friendly for field employees in Texas and Illinois

### Connect to Goals
- **Predictability:** Finance sees every request before spend occurs
- **Budget Accountability:** Approval routing enforces policy automatically

---

## Episode 2: Flexible Fulfillment — Card vs PO (7-10 min)

### The Problem
When a request is approved, there's no structured way to fulfill it. Sometimes it goes on a manager card. Sometimes the employee pays out of pocket and submits for reimbursement. Equipment and vendor purchases have no formal PO process — AP manually matches invoices to email approvals.

### The Ramp Solution: Approved Request → Right Instrument

**Path A: Virtual P-Card (Operational & Software Spend)**

What to show:
- Approved intake request → issue virtual card
- Card controls: spending limit matches approved amount, merchant category restriction, expiration date
- Employee gets card details instantly (mobile/email)
- Transaction auto-codes to the GL line from the original request
- Single-use option for one-time purchases

Key talking points:
- "SaaS subscription approved for $500/month? Issue a virtual card locked to that vendor and amount."
- "The employee doesn't need to use their own money. No more reimbursements for operational spend."
- "When the transaction clears, it's already coded — your accountants don't touch it."

**Path B: Purchase Order (Equipment & Vendor Purchases)**

What to show:
- Approved intake request → create formal PO
- PO includes: vendor, line items, quantities, unit prices, payment terms
- PO sent to vendor (email/portal)
- PO status tracking: issued → acknowledged → partially received → fully received
- PO number ties to future invoices for matching

Key talking points:
- "For your manufacturing components and equipment — these need a formal PO, not a card."
- "The PO carries the approval chain from the original request. When the invoice arrives, AP already knows it was approved."
- "This eliminates the email-PDF-as-backup workflow. The approval lives in the system."

**The Flexibility Story:**
- "Michael, here's what I want you to see — one intake process, two fulfillment paths. Your team submits the same way regardless. The system routes to the right instrument based on rules you define."
- Software under $5K? → Virtual card
- Equipment or vendor contract? → PO
- Recurring service retainer? → Recurring virtual card with monthly limit

### Connect to Goals
- **Budget Accountability:** Every spend instrument ties back to an approved request with a budget line
- **Predictability:** Committed spend is visible the moment a card is issued or PO is created

---

## Episode 3: Bill Pay + Invoice Processing (7-10 min)

### The Problem
AP processes 500-700 invoices per month. Most are unplanned and unpredictable. Invoices arrive by email. AP manually codes them in the ERP. Approvals happen over email or Slack. If a pre-approval exists, AP saves the email as a PDF and attaches it to the invoice. Canadian supplier payments in CAD add a manual reconciliation step.

### The Ramp Solution: Bill Pay with AI + Matching

**Invoice Ingestion:**

What to show:
- Multiple intake channels: email forwarding (ap@aurora.ramp.com), upload, vendor portal
- AI-powered data extraction: vendor, amount, line items, due date, PO number
- Auto-coding: AI suggests GL account, department, cost center based on vendor history and line items
- Confidence scoring: high-confidence items auto-code, low-confidence flagged for review

Key talking points:
- "Your AP team processes 600+ invoices a month. Right now, every one of those gets manually coded. Ramp's AI reads the invoice and suggests the coding based on your Chart of Accounts and historical patterns."
- "High-confidence matches go straight through. Your team only touches exceptions."

**PO-Tied Invoices (Three-Way Matching):**

What to show:
- Invoice arrives → Ramp matches to open PO by PO number or vendor
- Three-way match: PO amount/items ↔ Receipt confirmation ↔ Invoice amount/items
- Match tolerance rules (e.g., within 5% or $100)
- Auto-approve on clean match; flag exceptions (over-billed, quantity mismatch)

Key talking points:
- "For your equipment and vendor invoices — when a PO exists, Ramp automatically matches the invoice to the PO and the receipt. If all three align, it's approved for payment with zero manual work."
- "If there's a discrepancy — say the invoice is $500 over the PO — it flags for your AP Manager to review. Your team manages exceptions, not routine matching."

**Non-PO Invoices:**

What to show:
- Invoice arrives without a PO → enters approval workflow
- Routing based on amount, vendor, category
- Approver sees invoice details + AI-suggested coding
- Approve/reject with one click

Key talking points:
- "Not everything will have a PO — that's reality. For those invoices, Ramp routes them through an approval workflow based on your rules. No more chasing approvals over email."

**Payment Execution:**

What to show:
- Approved invoices → payment scheduling
- Payment methods: ACH (2-3 days), wire (same-day), check (5-7 days)
- **Multi-currency: CAD payments to Canadian suppliers** — automatic FX conversion, no manual reconciliation
- Payment status tracking

Key talking points:
- "You mentioned your team frequently pays Canadian suppliers in CAD, and reconciliation is a manual headache. Ramp handles the currency conversion natively — your AP team pays in CAD, it reconciles in USD automatically."
- "Your AP team stops being a processing center and starts being a control center."

### Connect to Goals
- **AP Workload Reduction:** AI coding + auto-matching + automated routing eliminates the manual grind
- **Budget Accountability:** Every invoice ties to an approval (PO or workflow)
- **Expansion Readiness:** Multi-currency payments are native, not bolted on

---

## Episode 4: Visibility + Budget Control (5-7 min)

### The Problem
Department heads manage budgets in spreadsheets. The CFO has no real-time view of approved but not yet spent funds, open commitments, or outstanding obligations. Monthly spend is unpredictable. Finance operates in rearview mode.

### The Ramp Solution: Real-Time Spend Intelligence

**What to show:**
- Executive dashboard: total spend by department, category, vendor
- **Committed spend view:** approved requests + issued POs + pending invoices — this is the forward-looking visibility the CFO wants
- Budget vs actual: department-level tracking replacing spreadsheets
- Trend analysis: month-over-month, anomaly detection
- Policy agents: AI-powered alerts for unusual spend patterns

**Key talking points:**
- "Your CFO told the AE that monthly spend is unpredictable and there's no forward-looking visibility. This dashboard changes that — it shows not just what you've spent, but what you've committed to spend."
- "Right now, department heads track budgets in spreadsheets that are stale the moment they're updated. Here, budget tracking is live — every approved request, every issued card, every PO deducts from the budget in real-time."
- "Policy agents monitor continuously. If a department is trending over budget or a vendor's charges spike, the system flags it before it becomes a month-end surprise."

**Budget management detail:**
- Set budgets by department, category, or project
- Approved-but-not-spent shows as committed (reduces available budget)
- Alerts when budget utilization hits thresholds (75%, 90%, 100%)
- Lock down further requests when budget exhausted

### Connect to Goals
- **Predictability:** Forward-looking committed spend replaces rearview reporting
- **Budget Accountability:** Real-time tracking replaces stale spreadsheets

---

## Episode 5: Multi-Currency + Expansion Readiness (3-5 min)

### The Problem
Aurora already pays Canadian suppliers in CAD, requiring manual reconciliation. In 18-24 months, they plan to open a Canadian entity — which will need local card issuing, multi-currency reporting, and potentially a separate accounting structure.

### The Ramp Solution: Build Today for Tomorrow

**Current Need (CAD Payments):**
- Multi-currency Bill Pay supports 150+ currencies
- Pay Canadian vendors in CAD natively
- Automatic FX conversion at competitive rates
- Reconciliation in USD for Aurora's books
- No manual spreadsheet step

**Future Need (Canadian Entity):**
- Ramp supports multi-entity management
- Local card issuing in CAD (Ramp launched CAD issuing in 2025)
- Consolidated reporting across entities
- Separate CoA mapping per entity if needed
- Same platform, same workflows, same API

**Key talking points:**
- "You're already paying in CAD today — Ramp handles that natively. But what I want you to think about is 18 months from now when you open that Canadian entity."
- "The P2P workflow we just walked through? It scales to Canada without rearchitecting. Same intake programs, same approval routing, same API integration. You add the entity and the Canadian team is live."
- "That's the difference between bolting on a tool and building on a platform."

### Connect to Goals
- **Expansion Readiness:** Infrastructure is in place before the entity opens
- **AP Workload Reduction:** CAD payments stop being a manual exception

---

## Implementation Approach

### Phase 1: Foundation (Weeks 1-2)
- SSO/SCIM setup (integrate with Aurora's identity provider)
- Employee provisioning from HRIS
- Spending policies configured (approval thresholds, department limits)
- Virtual card issuance for operational spend
- Basic expense workflow active

### Phase 2: Procurement + AP Automation (Weeks 3-4)
- Intake programs live (software, equipment, services)
- PO workflow active
- Bill Pay configured (invoice ingestion, AI coding, approval routing)
- ERP integration Phase 1 (read-only: transactions + bills out to ERP)
- Vendor onboarding (payment details, W-9 collection)

### Phase 3: Optimization (Weeks 5-8)
- Three-way matching enabled
- Policy agents configured
- Budget management replaces spreadsheets
- ERP integration Phase 2 (bidirectional: GL accounts + vendors synced)
- Multi-currency payments active (CAD)
- Advanced reporting + dashboards
- Employee training + adoption campaign

### Adoption Strategy
- Start with finance team (power users, 4 people) — Week 1
- Add department heads (budget owners, ~10 people) — Week 2
- Roll out to all employees (requestors, 260 people) — Week 3-4
- Phased: virtual cards first, then POs, then full P2P
- Training: 30-min live sessions + self-serve guides
- Champion program: 1 power user per department

---

## Objection Responses

| Objection | Response |
|---|---|
| "Our ERP doesn't integrate natively" | "That's exactly why we designed the API discussion. Ramp's REST API gives you programmatic access to every data type we discussed. Many of our mid-market customers build lightweight middleware — it's not a six-month project." |
| "We've tried tools before and adoption failed" | "That's why the phased approach matters. We don't flip a switch on day one. We start with the finance team, prove value, then expand. Virtual cards are the easiest win — employees prefer them over reimbursements." |
| "We're only 260 people, is this overkill?" | "At 260 and growing, you're at the exact inflection point. The manual processes that work at 100 people break at 300. Building this now means your finance team doesn't need to double when Aurora doubles." |
| "How long until we see ROI?" | "Most customers see measurable time savings within the first month. Spend savings compound — by month 3, you'll have data on where Ramp is finding savings you weren't looking for." |
| "What about our Canadian expansion?" | "Ramp launched local CAD card issuing in 2025. When you open that entity, you add it to the same platform — same workflows, same API, same reporting. No migration, no new vendor." |
