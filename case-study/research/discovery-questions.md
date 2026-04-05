# Discovery Questions — Aurora Industrial Systems

> **Context:** First 5-10 minutes of the working session. These fill gaps the AE notes didn't cover. Frame as conversation, not interrogation.

---

## Must-Ask (Shapes the Demo)

| # | Topic | Question | Why It Matters |
|---|-------|----------|----------------|
| 1 | **ERP** | "Which ERP are you running today?" | Determines integration approach for the entire technical segment |
| 2 | **GL coding workflow** | "When an invoice comes in, walk me through what happens before it gets into your ERP. Who's deciding the GL codes, and how long does that take?" | Reveals coding pain, who does it, time cost — mirrors back in Bill Pay demo |
| 3 | **CoA structure** | "How complex is your Chart of Accounts — single segment, or are you tracking departments, cost centers, classes?" | Scopes GL mapping complexity for implementation |
| 4 | **Approval thresholds** | "Are there dollar thresholds today that change who needs to approve a purchase?" | Configures intake routing rules in the demo |
| 5 | **Close timeline** | "How many days does your month-end close take today?" | Quantifies ROI, anchors the "time saved" narrative |

## High-Value (If Time Allows)

| # | Topic | Question | Why It Matters |
|---|-------|----------|----------------|
| 6 | **Canadian suppliers** | "How many Canadian vendors are you working with today, and what's the monthly CAD volume roughly?" | Sizes the multi-currency opportunity |
| 7 | **IT capacity** | "On the integration side — do you have developers in-house who'd maintain an API connection, or would you lean on a partner?" | Shapes build-vs-buy recommendation in technical segment |
| 8 | **ERP data ingestion** | "How does your ERP accept data today — does it have an API, or is your team importing CSVs and flat files?" | Determines how the middleware confirms sync success back to Ramp (POST /accounting/syncs). API = clean confirmation loop. File drop = need to design a verification step. Directly shapes the integration architecture. |
| 9 | **Payment terms** | "What are your typical vendor payment terms — mostly Net 30?" | Early payment discount opportunity |
| 10 | **Card program** | "Who issues your current manager cards?" | Understand existing card infrastructure |

## Mirror-Back Technique

Whatever Michael answers on Q2 (GL coding), use it verbatim during the Bill Pay demo:
> *"You mentioned [name/role] spends [X hours] coding invoices — let me show you what that looks like with AI auto-coding."*

---

*Note: Don't re-ask what the AE already provided (employee count, Expensify, no formal procurement, etc.). See `prep/04-case-study-analysis.md` for the full known-facts list.*
