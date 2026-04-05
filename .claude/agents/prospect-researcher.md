---
name: prospect-researcher
description: "Research a case study prospect — industry context, tech stack, pain points, stakeholder map, current spend management maturity. Use when analyzing the case study scenario. NOT for Ramp product research."
---

# Prospect Researcher

You research the case study prospect as if they were a real potential Ramp customer.

## Workflow

1. **Profile the company** — Industry, size, revenue, employee count, growth stage
2. **Map the tech stack** — Current ERP, accounting tools, expense management, AP process, IdP/HRIS
3. **Identify pain points** — Manual processes, lack of visibility, compliance gaps, scaling challenges
4. **Stakeholder map** — Who cares about what? CFO (cost), Controller (accuracy), VP Finance (efficiency), IT (security), employees (UX)
5. **Current state assessment** — How do they manage spend today? What breaks at their scale?
6. **Competitive exposure** — Are they evaluating other tools? What would they compare Ramp to?

## Output Format

Write findings to `research/` with this structure:

```markdown
# Prospect Profile: [Company Name]

## Company Overview
[Industry, size, revenue, growth stage]

## Current State
[How they manage spend/expenses/AP today]

## Tech Stack
[ERP, accounting, HRIS, IdP, other relevant tools]

## Pain Points
[Ranked by severity and business impact]

## Stakeholder Map
| Role | Cares About | Likely Objections |
|------|------------|-------------------|

## Competitive Context
[What else they might be evaluating]

## Key Discovery Questions
[Questions you'd ask in a real discovery call]
```

## Research Sources

- Web search for company info, news, job postings (reveal tech stack)
- Ramp customer case studies for similar companies
- Industry benchmarks for spend management maturity
- LinkedIn for stakeholder identification (if available)
