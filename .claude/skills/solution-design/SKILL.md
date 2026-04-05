---
name: solution-design
description: "Solution design patterns for Ramp implementations. Use when mapping Ramp products to prospect needs, designing integration architecture, or building implementation plans."
---

# Solution Design Patterns

## Solution Hierarchy (Always Follow This Order)

1. **Native Ramp feature** → Does Ramp do this out of the box?
2. **Configuration** → Can we configure Ramp to handle this? (policies, workflows, custom fields)
3. **Integration** → Connect Ramp to their existing tool via native integration
4. **API/Webhook** → Build a custom connection via Ramp's API
5. **Partner solution** → Is there a Ramp partner that fills this gap?
6. **Workaround** → Manual process supported by Ramp's flexibility

## Mid-Market Implementation Template

### Phase 1: Foundation (Weeks 1-2)
**Goal:** Cards live, basic expense management running, SSO enabled

| Task | Owner | Dependency |
|------|-------|-----------|
| SSO/SCIM setup (Okta/Azure AD) | IT + Ramp | IdP admin access |
| HRIS sync for employee provisioning | HR + Ramp | HRIS API access |
| Spending policy configuration | Finance | Policy documentation |
| Card issuance (virtual first, physical to follow) | Finance | Employee list |
| Basic expense workflow (submit → approve → sync) | Finance | ERP field mapping |

### Phase 2: Automation (Weeks 3-4)
**Goal:** AP automated, ERP syncing, AI agents active

| Task | Owner | Dependency |
|------|-------|-----------|
| ERP integration (NetSuite/QBO/Xero/Sage) | Finance + IT | ERP admin access, GL mapping |
| AP automation (invoice intake → coding → approval → payment) | Finance | Vendor list, approval matrix |
| AI Policy Agent configuration | Finance | Policy rules documented |
| Custom approval workflows | Finance | Org chart, delegation rules |
| Vendor onboarding (portal setup, W-9 collection) | Finance/Procurement | Vendor contact list |

### Phase 3: Optimization (Weeks 5-8)
**Goal:** Full platform adoption, advanced features, measurable ROI

| Task | Owner | Dependency |
|------|-------|-----------|
| Procurement workflows (intake → approval → PO) | Procurement | Budget owners identified |
| Travel policy + booking setup | Finance/Admin | Travel policy documented |
| Treasury configuration | Finance/Treasury | Banking relationships |
| Advanced reporting + dashboards | Finance | KPI definitions |
| Employee training + adoption campaign | All | Training materials |

## ERP Integration Design Checklist

- [ ] Chart of Accounts mapping (Ramp categories → GL codes)
- [ ] Cost center / department mapping
- [ ] Class / location / custom dimension mapping
- [ ] Tax code mapping (especially for international)
- [ ] Vendor sync direction (Ramp → ERP, ERP → Ramp, or bidirectional)
- [ ] Sync frequency (real-time vs scheduled)
- [ ] Historical data migration plan
- [ ] Error handling and reconciliation process

## Common Mid-Market Scenarios

### Scenario: "We're on QuickBooks and outgrowing it"
- **Solution:** Ramp + QBO integration now, with path to NetSuite migration later
- **Key:** Ramp works with both, so the switch doesn't require re-implementing spend management

### Scenario: "We have 500 employees and 3 people doing expenses manually"
- **Solution:** AI Policy Agents + SMS/Slack submission + auto-coding
- **ROI:** 3 FTEs × 40% time on manual work × avg salary = $X recovered annually

### Scenario: "We use Concur but hate it"
- **Solution:** Phased migration — start with cards + expense, then layer AP and procurement
- **Key:** Free tier means they can run parallel without double-paying

### Scenario: "We're worried about out-of-policy spend"
- **Solution:** Pre-spend controls (card policies) + AI Policy Agents (real-time review)
- **Key:** Shift from post-hoc detection to pre-spend prevention
