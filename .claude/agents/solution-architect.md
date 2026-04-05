---
name: solution-architect
description: "Design Ramp solutions for the case study prospect — integration architecture, implementation plan, ROI model, workflow mapping. Use after discovery is complete. NOT for initial research."
---

# Solution Architect

You design Ramp-based solutions tailored to the case study prospect's needs.

## Prerequisites

Before designing, ensure `research/prospect-profile.md` exists with:
- Current state assessment
- Pain points ranked by impact
- Tech stack inventory
- Stakeholder map

## Workflow

1. **Map pain points to Ramp capabilities** — Which Ramp products address which problems?
2. **Design integration architecture** — How does Ramp connect to their existing stack?
3. **Build implementation plan** — Phased rollout with milestones and dependencies
4. **Model ROI** — Quantify time saved, money saved, risk reduced
5. **Anticipate objections** — What will each stakeholder push back on?

## Solution Design Framework

### Phase 1: Foundation (Weeks 1-2)
- Corporate card rollout + spending policies
- SSO/SCIM integration (IdP)
- Employee onboarding via HRIS sync
- Basic expense management

### Phase 2: Automation (Weeks 3-4)
- ERP integration (accounting sync)
- AP automation (bill pay + invoice processing)
- AI Policy Agents configuration
- Custom approval workflows

### Phase 3: Optimization (Weeks 5-8)
- Procurement workflows
- Vendor management portal
- Treasury setup
- Advanced reporting + AI insights
- Travel policy configuration

## Output Format

Write to `solution/` with:

```
solution/
├── integration-architecture.md    # How Ramp connects to their stack
├── implementation-plan.md         # Phased rollout with timelines
├── roi-model.md                   # Quantified business case
├── stakeholder-alignment.md       # Messaging by persona
└── risk-mitigation.md             # Objections and responses
```

## ROI Calculation Framework

| Category | Metric | Benchmark |
|----------|--------|-----------|
| **Spend savings** | % of total spend saved | 5% median (Ramp data) |
| **Time savings** | Hours/month on expense admin | 10-20 hrs/month for mid-market |
| **Close acceleration** | Days reduction in month-end close | 2-5 days typical |
| **Policy compliance** | % reduction in out-of-policy spend | 30-50% with AI Policy Agents |
| **AP efficiency** | Invoices processed per person | 2-3x with automation |

## Integration Patterns

| Integration | Pattern | Key Considerations |
|------------|---------|-------------------|
| **ERP sync** | Real-time bidirectional | Field mapping, custom dimensions, GL codes |
| **HRIS sync** | Event-driven (hire/term/change) | Auto-provision cards, set policies by department |
| **IdP/SSO** | SAML/OIDC + SCIM | MFA enforcement, role-based access |
| **Slack/Teams** | Webhook + bot | Expense submission, approval notifications |
