# Pain Points & Talk Track Ammo — Aurora Industrial Systems

> **Purpose:** Validated pain points and sharp framing lines to weave into the demo. Organized by concept area, mapped to demo episodes.

---

## Committed vs Actual Spend (Episodes 1 & 4 — Intake + Dashboards)

**Pains:**
- Budget tracked in spreadsheets shows only actual spend — no visibility into what's already committed
- A department can look like it has $50K left when $40K is already spoken for in approved POs
- CFO gets surprised at month-end when "available" budget was actually spent weeks ago
- No single view of budgeted vs committed vs actual

**Talk track ammo:**
- "The middle — which is where all the risk lives — is invisible because it's scattered across emails, PDFs, and spreadsheets."
- "A PO is a contractual obligation. The moment it's approved, that money is spoken for — but right now nobody sees that until the invoice arrives."
- "You don't have a spending problem. You have a visibility problem."

---

## Three-Way Matching (Episode 3 — Bill Pay)

**Pains:**
- AP manually cross-references invoices against email PDFs for 500-700 invoices/month
- No systematic way to catch over-billing, duplicate invoices, or billing for undelivered goods
- Without matching, Aurora could be paying for goods they never received
- Exception handling is ad hoc — no formal process for discrepancies

**Talk track ammo:**
- "Without three-way matching, your team is trusting every invoice at face value. That's a risk that scales with volume."
- "At 500-700 invoices a month, even a 2% error rate is 10-14 invoices with problems every month that nobody catches."
- "The match answers one question: did we get what we ordered, and are we being billed correctly for it?"

---

## GL Coding (Episode 3 — Bill Pay + AI Auto-Coding)

**Pains:**
- Every invoice needs manual GL classification before it can enter the ERP
- Clerk must know the full CoA structure and pick the right account, department, and cost center per line item
- Miscoded transactions mean wrong financials, caught (if at all) at month-end close
- New hires take months to learn the CoA well enough to code accurately
- Multi-dimensional CoA multiplies decisions per line item

**Talk track ammo:**
- "GL coding is the bottleneck between 'invoice received' and 'data in your ERP.' Right now that bottleneck is entirely manual."
- "Every miscoded invoice becomes a fire drill at close."
- "GL coding isn't just data entry — it's the accuracy of your financials. Every wrong code means a correction at close, which means your close takes longer. That's the real cost."

---

## Month-End Close (Overarching — Ties All Episodes Together)

**Pains:**
- 4-person team running a close process designed for a company half their size
- Chasing uncoded invoices, unmatched POs, missing receipts — all upstream problems that pile up at close
- Every manual step earlier in P2P (coding, matching, export) becomes a correction at close
- Accruals are guesswork without committed spend visibility
- Industry benchmark: mid-market close takes 5-10 business days; Aurora likely at the high end or worse

**Aurora's close process today (memorize this sequence):**
1. Chase outstanding invoices, complete three-way matching
2. Verify GL coding — correct any misclassifications
3. Book accruals for anything received but not yet invoiced
4. Revalue foreign currency payables (CAD)
5. Reconcile GL to bank statements
6. Post adjustments, lock the period
7. Produce financial statements (P&L, balance sheet, cash flow)

**Talk track ammo:**
- "Garbage in during the month = pain at close. Everything we've looked at today — intake, matching, coding, export — is a close problem in disguise."
- "If your close takes 8 days today, the question isn't 'how do we close faster' — it's 'how do we stop creating close problems during the month.'"
- "Three-way matching, auto-coding, and real-time ERP sync aren't three separate wins. They compound — each one removes a step your team is doing manually at close."

---

## AP Workload (Episodes 2, 3, 5 — Fulfillment + Bill Pay + Reporting)

**Pains:**
- 500-700 invoices/month across 4 people = 125-175 invoices per person per month
- Manual data entry from invoice → spreadsheet/coding → ERP
- No automation between receipt of invoice and payment execution
- AP team is reactive (processing what arrives) rather than strategic (managing cash flow, vendor relationships)

**Talk track ammo:**
- "Your AP team isn't doing accounts payable — they're doing data entry. Ramp gives them back the time to actually manage payables."
- "125 invoices per person per month, manually coded and exported. That's not a process — that's a backlog."

---

## ERP Integration Gap (Episode 5 — API/Technical Segment)

**Pains:**
- Manual export to ERP means data is always lagging behind reality
- No real-time sync = reconciliation headaches at close
- Legacy cloud ERP with no native integration
- Risk of human error on every manual export (wrong fields, missed transactions, duplicate entries)

**Talk track ammo:**
- "Every manual export is a chance for error. API sync eliminates the gap between 'transaction happens' and 'ERP knows about it.'"
- "The question isn't whether to integrate — it's whether you want your team exporting CSVs for the next 3 years or whether we solve it once."

---

## Accruals (Month-End Close — Ties to Committed Spend)

**Pains:**
- At close, AP must estimate expenses for goods/services received but not yet invoiced
- Without committed spend visibility, accruals are guesswork — "what's out there that we haven't been billed for?"
- If accruals are wrong, financials misstate expenses for the period — understated in one month, overstated the next
- Every outstanding PO without an invoice is a potential accrual the team has to manually track down

**Talk track ammo:**
- "With committed spend tracked from the moment a request is approved, your close accruals practically write themselves."
- "Right now your team is estimating what they owe at close. With PO visibility, they'd know exactly."

**Key distinction (know this, don't necessarily say it):**
- AP = invoice received, not yet paid (known amount)
- Accrual = goods/services consumed, no invoice yet (estimated amount)
- Both are liabilities. The difference is whether the invoice exists yet.

---

## Multi-Currency / FX (Episode 4 — CAD Payments + Expansion)

**Pains:**
- Manual FX rate tracking for Canadian vendor payments
- Reconciliation across currencies: bank statement in USD, invoice in CAD, vendor paid in CAD
- FX gains/losses must be calculated and booked manually at close (unrealized on open payables, realized on actual payments)
- Canadian entity in 18-24 months will multiply this pain if the process stays manual

**Talk track ammo:**
- "Today you're manually tracking exchange rates and reconciling across currencies. Ramp pays in CAD natively — you see the USD impact in real time, no spreadsheet reconciliation."
- "You're planning a Canadian entity in 18-24 months. The question is whether you build a process that scales now, or rearchitect later."
- "Multi-currency isn't just a payment feature — it's a close problem. Every open CAD payable needs revaluation at month-end."

**Key concept (know this, don't necessarily say it):**
- Unrealized FX gain/loss = revaluing open payables at close (paper gain/loss, could reverse)
- Realized FX gain/loss = actual conversion at payment (real cash impact)
- Both hit a "Foreign Exchange Gain/Loss" GL account

---

*These are framing tools, not scripts. Use the language that fits the moment. Mirror Michael's own words from discovery wherever possible.*
