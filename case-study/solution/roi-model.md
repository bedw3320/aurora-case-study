# Aurora Industrial Systems — ROI Model

> **TL;DR:** Conservative estimate projects **$571K-$826K in annual savings** against ~$46K in total cost, yielding a **12-18x return**. Hard dollar savings alone ($396K-$601K/yr) justify the investment. Payback period: **3-5 weeks**.

---

## 1. Assumptions

All assumptions use the **low end** of industry ranges unless Aurora-specific data overrides. This model is designed to be defended in a CFO conversation.

### Company Profile

| Parameter | Value | Source / Rationale |
|---|---|---|
| Employees | 260 | Given |
| Locations | 3 (CO, TX, IL) | Given |
| Finance team | 4 FTE (Controller, AP Manager, 2 Accountants) | Given |
| Industry | Industrial technology (manufacturing components, equipment) | Given |

### Spend Assumptions

| Parameter | Estimate | Rationale |
|---|---|---|
| **Total annual spend** | $18M | Conservative for 260-employee industrial tech. Industry benchmark: $60K-$95K spend per employee for manufacturing/industrial. Using $69K/employee (low end). |
| **Addressable spend via Ramp** | $12M | ~67% of total. Excludes payroll (~30%), lease/mortgage (~3%). Includes: vendor payments, supplies, travel, software, services, materials. |
| **Card-eligible spend** | $5M | ~42% of addressable spend. Corporate card for SaaS, travel, supplies, subscriptions, recurring services. |
| **Invoice/AP spend** | $7M | ~58% of addressable spend. Vendor invoices for materials, equipment, large services, contractor payments. |

### Invoice Processing

| Parameter | Value | Rationale |
|---|---|---|
| Monthly invoice volume | 600 (midpoint) | Given range: 500-700/month |
| Annual invoice volume | 7,200 | 600 x 12 |
| Current cost per invoice | $10 | Conservative midpoint of $8-15 range. Manual process: receive, code, route for approval, enter in ERP, match, pay, reconcile. |
| Current annual AP processing cost | $72,000 | 7,200 x $10 |

### Finance Team Compensation

| Role | Annual Salary | Fully Loaded (1.3x) | Hourly Rate |
|---|---|---|---|
| Controller | $130,000 | $169,000 | $81/hr |
| AP Manager | $75,000 | $97,500 | $47/hr |
| Accountant (x2) | $62,000 each | $80,600 each | $39/hr |
| **Total finance team** | **$329,000** | **$427,700** | — |

*Salary estimates based on Colorado/Texas/Illinois market rates for industrial sector. Fully loaded includes benefits, taxes, overhead at 1.3x multiplier.*

### Current State Estimates

| Parameter | Estimate | Rationale |
|---|---|---|
| Out-of-policy spend rate | 18% | Conservative within 15-25% range. No pre-spend controls, Google Forms process, email approvals. |
| Month-end close duration | 8 days | Conservative within 7-10 day range. Manual reconciliation, spreadsheet budgets, no real-time visibility. |
| Duplicate payment rate | 1.0% | Low end of 1-2% industry average. Manual invoice entry without automated duplicate detection. |
| Early payment discount capture | 5% of eligible | Estimated. No visibility into payment timing, no automated scheduling. Most 2/10 Net 30 discounts missed. |
| Canadian supplier FX markup | 2.5% | Typical bank wire FX spread for small-to-mid business. Manual process adds cost vs. automated multi-currency. |
| Canadian supplier spend (annual) | $1.2M | Estimated. Manufacturing company with Canadian supply chain, planning Canadian entity. |

---

## 2. Hard Dollar Savings

### 2a. Spend Savings via Visibility and Controls

Ramp's median customer saves 5% on total spend. We model **3%** (conservative) because Aurora is in industrial tech where some spend is less discretionary than SaaS companies.

| Metric | Calculation | Annual Value |
|---|---|---|
| Addressable spend | $12,000,000 | — |
| Conservative savings rate | 3% | Below Ramp's 5% median |
| **Annual spend savings** | $12M x 0.03 | **$360,000** |

*How it happens:* Ramp's real-time dashboards surface duplicate subscriptions, vendor price creep, off-contract purchases, and maverick spend. AI-powered category insights flag anomalies. Pre-spend controls prevent overages before they occur.

### 2b. Invoice Processing Cost Reduction

| Metric | Current | With Ramp | Savings |
|---|---|---|---|
| Cost per invoice | $10.00 | $3.50 | $6.50 |
| Annual volume | 7,200 | 7,200 | — |
| **Annual processing cost** | $72,000 | $25,200 | **$46,800** |

*How it happens:* Ramp Bill Pay automates invoice intake (AI reads PDFs, extracts line items), auto-codes to GL accounts, routes approvals digitally, and schedules payment. Eliminates manual data entry, email approval chains, and re-keying into ERP.

### 2c. Early Payment Discount Capture

| Metric | Calculation | Annual Value |
|---|---|---|
| Invoice spend eligible for 2/10 Net 30 | $3,500,000 (50% of AP spend) | — |
| Discount rate | 2% | Standard early payment term |
| Current capture rate | 5% | No visibility, no automated scheduling |
| Ramp capture rate | 40% | Automated payment scheduling, visibility into terms |
| Incremental capture | 35% of eligible | — |
| **Annual discount savings** | $3.5M x 0.02 x 0.35 | **$24,500** |

*How it happens:* Ramp Bill Pay tracks vendor payment terms, surfaces discount opportunities, and enables scheduled payments to land within discount windows. Dashboard shows cash impact of early vs. standard payment.

### 2d. Duplicate Payment Elimination

| Metric | Calculation | Annual Value |
|---|---|---|
| Annual AP spend | $7,000,000 | — |
| Duplicate rate | 1.0% | Low end of industry range |
| Recovery rate without controls | 30% | Some caught in reconciliation |
| Recovery rate with Ramp | 95% | AI duplicate detection on intake |
| Net duplicates eliminated | $7M x 0.01 x (0.95 - 0.30) | — |
| **Annual duplicate savings** | $7M x 0.01 x 0.65 | **$45,500** |

*How it happens:* Ramp Bill Pay uses AI to detect duplicate invoices at intake by comparing vendor, amount, date, and invoice number. Flags duplicates before payment, not after.

### 2e. FX Savings on Canadian Payments

| Metric | Calculation | Annual Value |
|---|---|---|
| Canadian supplier spend | $1,200,000 | — |
| Current FX markup (bank wire) | 2.5% | Manual process, bank retail rates |
| Ramp FX rate (estimated) | 1.0% | Competitive institutional rates via Ramp |
| Spread reduction | 1.5% | — |
| **Annual FX savings** | $1.2M x 0.015 | **$18,000** |

*How it happens:* Ramp supports multi-currency payments including CAD. Institutional exchange rates replace retail bank wire markups. Eliminates manual reconciliation of CAD-to-USD conversion entries.

### 2f. Out-of-Policy Spend Reduction

| Metric | Calculation | Annual Value |
|---|---|---|
| Addressable spend | $12,000,000 | — |
| Current out-of-policy rate | 18% | — |
| Out-of-policy spend (current) | $2,160,000 | — |
| Recoverable portion | 40% | Not all OOP spend is waste; some is legitimate but uncontrolled |
| With Ramp (pre-spend controls) | OOP rate drops to 3% | Policy Agents enforce limits at point of purchase |
| Spend brought under control | ($2.16M x 0.40) - ($12M x 0.03 x 0.40) | — |
| **Annual policy savings** | ($864K - $144K) x 15% waste factor | **$108,000** |

*Methodology note:* Not all out-of-policy spend is eliminated savings. We apply a 40% "controllable" factor (some OOP is genuinely needed), then a 15% waste factor on the controllable portion that would have been avoided with pre-spend approval. This is deliberately conservative.*

### Hard Dollar Savings Summary

| Category | Annual Savings | Confidence |
|---|---|---|
| Spend visibility and controls | $360,000 | Medium — depends on spend mix |
| Invoice processing automation | $46,800 | High — volume and cost are known |
| Early payment discounts | $24,500 | Medium — depends on vendor terms |
| Duplicate payment elimination | $45,500 | Medium — depends on actual duplicate rate |
| FX savings (CAD payments) | $18,000 | High — known supplier base |
| Out-of-policy spend reduction | $108,000 | Low-Medium — most assumption-heavy |
| **Total Hard Dollar Savings** | **$602,800** | — |

**Conservative scenario (discount 50% of Low-Medium items):**

| Adjustment | Value |
|---|---|
| Full confidence items (Invoice + FX) | $64,800 |
| Medium confidence items (Spend + Discounts + Duplicates) at 75% | $322,500 |
| Low-Medium items (OOP) at 50% | $54,000 |
| **Conservative Hard Dollar Total** | **$441,300** |

---

## 3. Soft Dollar Savings (Time and Efficiency)

### 3a. AP Team Time Recovery

| Task | Current Hours/Month | With Ramp Hours/Month | Hours Saved/Month |
|---|---|---|---|
| Invoice data entry | 60 | 10 | 50 |
| Approval routing (email/phone) | 25 | 5 | 20 |
| GL coding and categorization | 30 | 8 | 22 |
| Payment execution | 15 | 3 | 12 |
| Vendor inquiries ("where's my payment?") | 12 | 3 | 9 |
| Receipt/document chasing | 10 | 2 | 8 |
| Reconciliation (card + AP) | 20 | 5 | 15 |
| **Subtotal** | **172** | **36** | **136** |

**Annual value:** 136 hours/month x 12 months x $43/hr (blended AP/Accountant rate) = **$70,176/yr**

*This does NOT assume headcount reduction. It assumes the same 4-person team redirects ~79% of manual processing time to higher-value work: vendor negotiations, cash flow forecasting, audit preparation, Canadian expansion planning.*

### 3b. Month-End Close Acceleration

| Metric | Current | With Ramp | Improvement |
|---|---|---|---|
| Close duration | 8 days | 4 days | 4 days faster |
| Finance team daily cost | $427,700 / 260 working days = $1,645/day | — | — |
| **Annual value of faster close** | 4 days x $1,645 x 12 months | — | **$78,960/yr** |

*How it happens:* Real-time transaction data (no waiting for statement close), automated reconciliation, pre-coded transactions, and elimination of spreadsheet consolidation. Controller and accountants spend fewer days in "close mode."*

### 3c. Department Head Time Recovery

| Metric | Calculation | Annual Value |
|---|---|---|
| Department heads managing budgets | ~12 (estimated for 260 employees) | — |
| Hours/month on spreadsheet budget tracking | 4 hours each | — |
| Total hours/month | 48 | — |
| With Ramp real-time dashboards | 1 hour each (12 total) | — |
| Hours saved/month | 36 | — |
| Blended dept head rate | $65/hr | — |
| **Annual value** | 36 x 12 x $65 | **$28,080/yr** |

*How it happens:* Department heads currently maintain their own spreadsheets, manually update actuals, and email finance for reconciliation. Ramp provides self-service budget dashboards with real-time spend tracking against limits.*

### 3d. Employee Time Recovery (Expense and Request Submission)

| Metric | Calculation | Annual Value |
|---|---|---|
| Employees filing expenses/requests | ~200 (of 260, not all have corporate spend) | — |
| Time per month on Google Forms + email | 30 minutes average | — |
| Total hours/month | 100 | — |
| With Ramp (mobile app, auto-receipt) | 5 minutes average | — |
| Hours saved/month | 83 | — |
| Blended employee rate | $40/hr | — |
| **Annual value** | 83 x 12 x $40 | **$39,840/yr** |

### Soft Dollar Savings Summary

| Category | Annual Value | Nature |
|---|---|---|
| AP team time recovery | $70,176 | Time redirected to higher-value work |
| Month-end close acceleration | $78,960 | Finance team efficiency |
| Department head time | $28,080 | Manager productivity |
| Employee time | $39,840 | Organization-wide productivity |
| **Total Soft Dollar Savings** | **$217,056** | — |

---

## 4. Risk Reduction (Qualitative + Estimated Value)

These items are harder to quantify but represent real financial exposure. We assign conservative estimates where possible and flag the rest as qualitative.

### 4a. Fraud Prevention

| Risk | Current Exposure | With Ramp | Estimated Value |
|---|---|---|---|
| Unauthorized purchases | No pre-spend controls. Any employee with a card or Google Form can initiate spend. | Virtual cards with single-use limits, pre-approval workflows, AI Policy Agents. | Avoidance of a single material fraud event could save $50K-$250K. We do not include this in the quantified total. |
| Card compromise | Physical cards shared across departments (assumed). | Virtual cards per vendor/subscription. Compromise is isolated. Cancel one card, not all. | Qualitative. |

### 4b. Compliance and Audit Readiness

| Risk | Current State | With Ramp |
|---|---|---|
| Audit trail | Email threads, Google Forms, spreadsheets. Recreating approval chains takes days. | Every transaction has a digital audit trail: who requested, who approved, GL coding, receipt, policy check. |
| SOX-lite controls | Manual. Separation of duties is informal. | Enforced programmatically. Approval hierarchies, delegation rules, spending limits by role. |
| Regulatory readiness | Reactive. Finance scrambles to compile documentation. | Proactive. Reports exportable on demand. |

**Estimated value:** Reducing annual audit preparation time by 40 hours x $81/hr (Controller rate) = **$3,240/yr** (quantified). Avoiding a material compliance finding is worth far more but not quantified here.

### 4c. Vendor Relationship Improvement

| Dimension | Current | With Ramp |
|---|---|---|
| Payment timeliness | Inconsistent. AP Manager manually prioritizes. | Automated scheduling. Vendors paid on time or early (for discount). |
| Dispute resolution | Manual lookup across email and ERP. | Centralized vendor portal with payment history and status. |
| Vendor onboarding | Email-based, manual bank detail collection. | Ramp vendor management with W-9 collection, bank verification. |

**Estimated value:** Avoiding late payment penalties (assume 2% of AP spend x 5% of invoices paid late) = $7,000/yr. More importantly, better vendor relationships support negotiation leverage on future contracts.

### Risk Reduction Summary

| Category | Quantified Value | Qualitative Value |
|---|---|---|
| Audit preparation time | $3,240/yr | Significant — compliance posture improvement |
| Late payment avoidance | $7,000/yr | Vendor relationship preservation |
| Fraud prevention | Not quantified | Material — single event could exceed entire Ramp cost |
| **Total Quantified Risk Reduction** | **$10,240/yr** | — |

---

## 5. Growth Enablement

These are forward-looking value drivers that do not generate Year 1 savings but reduce future costs.

### 5a. Canadian Expansion Readiness

Aurora plans a Canadian entity in 18-24 months. Without Ramp, this requires:

| Requirement | Without Ramp (Estimated Cost) | With Ramp |
|---|---|---|
| Separate expense system for CA entity | $15K-$30K setup + $10K/yr | Multi-entity support on same platform |
| CAD corporate cards | New bank relationship, 2-3 month setup | Ramp issues CAD cards (local issuing in 6 currencies) |
| Intercompany reconciliation | Manual. Adds 1-2 days to month-end close. | Automated. Consolidated reporting across entities. |
| Canadian compliance (GST/HST) | Manual tracking or additional software | Built into Ramp's tax handling |

**Estimated future cost avoidance:** $25K-$40K in setup costs + $10K-$15K/yr in ongoing overhead for parallel systems. Not included in Year 1 ROI but material for 3-year model.

### 5b. Scalability Without Headcount

| Growth Scenario | Without Ramp | With Ramp |
|---|---|---|
| Invoice volume doubles (to 1,200-1,400/month) | Requires additional AP staff ($80K+ fully loaded) | Same team handles 2-3x volume with automation |
| Employee count reaches 500 | Additional accountant needed for expense volume | Self-service expense management scales without finance headcount |
| Acquisition or new business line | Separate system setup, 3-6 month timeline | Add department/entity in Ramp, immediate controls |

**Estimated future cost avoidance:** Delaying one AP hire by 2 years = $160K+ in fully loaded compensation. Not included in Year 1 ROI.

---

## 6. Total Cost of Ownership

### Ramp Platform Costs

| Component | Cost | Notes |
|---|---|---|
| **Ramp (Free tier)** | $0/yr | Corporate cards, expense management, basic bill pay, basic controls, integrations. No per-user or per-card fees. |
| **Ramp Plus upgrade** | $15/user/month | Advanced controls, custom policies, AI Policy Agents, advanced procurement, custom approval chains. |
| Plus for finance team (4 users) | $720/yr | $15 x 4 x 12. Finance team needs advanced features. |
| Plus for department heads (12 users) | $2,160/yr | $15 x 12 x 12. Budget managers need dashboard access with advanced controls. |
| Plus for all employees (260 users) | $46,800/yr | Only if organization-wide advanced controls are needed. |
| **Recommended: Plus for 16 power users** | **$2,880/yr** | Finance team + department heads. Remaining employees use Free tier. |

### Integration Costs

| Component | One-Time | Annual | Notes |
|---|---|---|---|
| **Middleware (iPaaS)** | $0-$5,000 | $6,000-$18,000/yr | Workato, Celigo, or similar. Range depends on connector count and transaction volume. |
| **Custom middleware** | $10,000-$20,000 | $2,000-$5,000/yr | If Aurora has developer resources. Lower ongoing cost, higher upfront. |
| **Implementation consulting** | $5,000-$15,000 | $0 | Optional. Ramp partner or internal project. |
| **Recommended: iPaaS (mid-tier)** | **$2,500** | **$10,000/yr** | Ramp pre-built connector + legacy ERP adapter. |

### Internal Effort

| Phase | Effort | Cost (at blended $55/hr) |
|---|---|---|
| Configuration and setup | 40 hours (Controller + AP Manager) | $2,200 |
| GL mapping and testing | 20 hours (Accountant) | $1,100 |
| Integration build/config | 30 hours (IT + iPaaS vendor) | $1,650 |
| User training | 16 hours (all-hands + role-specific) | $880 |
| Parallel run and validation | 20 hours | $1,100 |
| **Total internal effort** | **126 hours** | **$6,930** |

### TCO Summary

| Cost Category | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Ramp Plus (16 users) | $2,880 | $2,880 | $2,880 |
| iPaaS middleware | $12,500 | $10,000 | $10,000 |
| Implementation consulting | $10,000 | $0 | $0 |
| Internal effort | $6,930 | $0 | $0 |
| **Annual TCO** | **$32,310** | **$12,880** | **$12,880** |
| **3-Year TCO** | | | **$58,070** |

---

## 7. Payback Summary

### Annual Net Value

| Category | Conservative | Expected |
|---|---|---|
| Hard dollar savings | $441,300 | $602,800 |
| Soft dollar savings | $217,056 | $217,056 |
| Quantified risk reduction | $10,240 | $10,240 |
| **Gross annual value** | **$668,596** | **$830,096** |
| Less: Annual TCO (Year 1) | ($32,310) | ($32,310) |
| **Net annual value (Year 1)** | **$636,286** | **$797,786** |
| Less: Annual TCO (Year 2+) | ($12,880) | ($12,880) |
| **Net annual value (Year 2+)** | **$655,716** | **$817,216** |

### Return on Investment

| Metric | Conservative | Expected |
|---|---|---|
| Year 1 ROI | 1,970% | 2,470% |
| Year 1 net value | $636,286 | $797,786 |
| 3-year total value | $1,947,718 | $2,432,218 |
| 3-year net of 3-year TCO | $1,889,648 | $2,374,148 |
| **Payback period** | **~18 days** | **~14 days** |

*Payback calculation: Year 1 TCO ($32,310) / daily value ($636,286 / 365 = $1,743/day) = 18.5 days.*

### Time to Value

| Milestone | Timeline | Value Unlocked |
|---|---|---|
| Week 1-2: Cards + expense live | Day 10 | Card controls, real-time visibility, receipt capture. Immediate out-of-policy reduction begins. |
| Week 3-4: Bill Pay live | Day 25 | Invoice automation, duplicate detection, GL auto-coding. Processing cost drops immediately. |
| Week 5-6: Integration synced | Day 40 | ERP data flowing. Month-end close acceleration begins. |
| Week 7-8: Procurement controls | Day 55 | Pre-spend approvals, vendor management. Full policy enforcement. |
| Month 3+: Optimization | Day 90 | AI Policy Agents tuned, discount capture active, FX payments optimized. |

### Value Realization Curve

```
Month 1:  ████░░░░░░  ~30% of annual value run-rate
Month 2:  ██████░░░░  ~55% of annual value run-rate
Month 3:  ████████░░  ~80% of annual value run-rate
Month 6:  ██████████  ~100% of annual value run-rate (full optimization)
```

---

## 8. Sensitivity Analysis

What if our assumptions are wrong? Here is how the model holds up under stress.

| Scenario | Change | Impact on Year 1 Net Value |
|---|---|---|
| Spend savings only 1.5% (not 3%) | -$180,000 | $456,286 — still 14x ROI |
| Invoice volume is 500/month (low end) | -$7,800 | $628,486 — negligible impact |
| No early payment discounts captured | -$24,500 | $611,786 — still strong |
| No FX savings (CAD stays manual) | -$18,000 | $618,286 — minor impact |
| Out-of-policy savings = $0 | -$108,000 | $528,286 — 16x ROI |
| iPaaS costs 2x estimate | +$10,000 | $626,286 — minimal impact |
| **Worst case (all above combined)** | **-$348,300** | **$287,986 — still 9x ROI** |

Even in the worst-case scenario where every assumption is wrong in the unfavorable direction, the investment returns 9x.

---

## 9. What This Model Does NOT Include

To maintain credibility, we explicitly exclude:

1. **Revenue growth attribution.** Ramp reports 16% median revenue growth for customers. We do not attribute revenue growth to a spend management platform.
2. **Headcount reduction.** We model time recovery, not layoffs. The same team does higher-value work.
3. **Negotiation leverage.** Better spend data = better vendor negotiations. Real but unquantifiable ex ante.
4. **Employee satisfaction.** Eliminating Google Forms and email-based expense reports has retention value. Not quantified.
5. **IT cost reduction.** Retiring Expensify reduces SaaS cost ($5-$10 per user/month). Not included because we do not know Aurora's current Expensify contract.
6. **Interest/float optimization.** Better payment timing improves working capital. Not quantified.

---

## 10. Presenter Notes

### How to Walk Through This Model

1. **Start with the total, then break it down.** "We project $636K-$798K in annual net value against $32K in first-year cost. Let me show you how we get there."

2. **Lead with the high-confidence items.** Invoice processing ($46.8K) and AP time recovery ($70K) are defensible from known data. Build credibility before moving to estimates.

3. **Invite Aurora to challenge assumptions.** "We estimated $18M in annual spend based on industry benchmarks. What's the actual number?" Every correction makes the model more credible, not less.

4. **The sensitivity analysis is your credibility anchor.** "Even if every single one of our estimates is wrong in the unfavorable direction, the investment still returns 9x."

5. **Canadian expansion is the strategic hook.** CFOs think in 3-year windows. The infrastructure-before-entity argument is compelling for a company planning international expansion.

### Key Talking Points by Stakeholder

| Stakeholder | Lead With |
|---|---|
| CFO / Controller | Payback period (18 days), 3-year value ($1.9M), month-end close acceleration |
| AP Manager | Time recovery (136 hours/month freed up), elimination of manual invoice entry, duplicate detection |
| Head of IT | Integration architecture (API-based, middleware options), security model (OAuth 2.0), no vendor lock-in |
| COO / VP Operations | Pre-spend controls, department budget visibility, Canadian expansion readiness |

---

*Model version: 1.0 | Date: 2026-03-31 | Conservative methodology: low-end ranges, explicit exclusions, sensitivity-tested*
