# AI Workflow Trace Log

Running log of how AI was used to prepare for and execute the Ramp Solutions Consultant case study. Each entry captures what was done, why, and the tools/methodology used.

Format: `[timestamp] [category] — description`

Categories: `RESEARCH` | `ARCHITECTURE` | `SKILL-PORT` | `ANALYSIS` | `STRATEGY` | `CASE-STUDY` | `TECHNICAL` | `WRITING` | `MOCK` | `REVIEW`

---

## 2026-03-31

### Session 1: Research + Workspace Architecture

`[16:30] RESEARCH` — Researched Ramp as a business using web search across multiple sources. Compiled company profile: $32B valuation, $1B+ revenue, 50K+ customers, full product suite (cards, expense, AP, procurement, travel, treasury, AI). Mapped competitive landscape (Brex, Concur, Airbase, Navan). Saved to `prep/01-ramp-company-research.md`.
- Sources: TechCrunch, Fortune, PRNewswire, Contrary Research, Sacra, Ramp.com

`[16:35] ANALYSIS` — Analyzed the Solutions Consultant JD against SE background. Mapped every JD requirement to transferable experience. Identified key gaps: accounting/finance domain knowledge (GL, AP, month-end close), IdP/HRIS/ERP integration patterns. Saved to `prep/02-role-analysis.md`.

`[16:40] RESEARCH` — Scraped Ramp's customer case studies (ramp.com/customers) and full 2025 release notes (ramp.com/blog/2025-release-notes). Catalogued every product launch: AI Policy Agents, AI Intake, zero-touch coding, Slack/SMS expense management, treasury, local issuing in 6 currencies. This became the foundation for the `/ramp-product` skill.

`[16:45] ARCHITECTURE` — Designed two-layer workspace architecture: `prep/` (private coaching) + `case-study/` (presentable artifact). Decision: separate layers because prep notes should never leak into deliverables, and the case-study folder IS the walkthrough artifact.

`[16:50] ARCHITECTURE` — Built Claude Code project structure: CLAUDE.md at each level, .claude/ with agents and skills, settings.local.json with appropriate permissions. Created 2 agents and 3 skills for case-study/, 1 agent for prep/.

`[17:00] SKILL-PORT` — Audited skills from a prior SE role for portability to this project. Classified each by relevance and adaptability. Selected 5 for porting: writer, interview-coach, competitive-positioning, presentation-prep, voice-profile. Adapted all to Ramp/fintech context with domain-specific frameworks (Challenger + Tell-Show-Tell + Enneagram coaching).

`[17:20] ARCHITECTURE` — Verification pass: confirmed all ported skills were fully adapted to new context with zero references to prior employer.

### Session 2: Context Engineering Optimization

`[17:30] ARCHITECTURE` — Restructured skill distribution. Identified that 4 skills (writer, ramp-product, competitive-positioning, voice-profile) are used by BOTH workspaces. Moved them to root `.claude/skills/` so they load from any working directory. Left 3 case-study-only skills in place (discovery, solution-design, presentation-prep).

`[17:35] ARCHITECTURE` — Rewrote all 3 CLAUDE.md files with cascading context architecture:
- Root: authoritative brain (identity, rules, routing table, shared skills, Ramp reference, anti-hallucination, error handling)
- prep/: additive only (file index, prep-only agent, coaching principles)
- case-study/: additive only (directory structure, case-study-only agents/skills, workflow, naming conventions)
No content duplication between levels.

`[17:40] ARCHITECTURE` — Created AGENTS.md with routing logic: trigger words → agent dispatch map. Enables Claude to auto-route "coach me" → interview-coach, "research the prospect" → prospect-researcher, "design the solution" → solution-architect.

`[17:45] RESEARCH` — Created accounting domain primer (`.claude/docs/accounting-concepts.md`): GL, Chart of Accounts, AP/AR, month-end close, accrual vs cash, three-way matching, SOX, ERP integration patterns (real-time vs batch, field mapping), IdP/HRIS concepts (SCIM, SAML), ROI calculation benchmarks. This fills the identified domain knowledge gap.

`[17:50] ARCHITECTURE` — Created 3 prompt templates for session management:
- `resume-session.md`: Copy-paste to pick up where you left off
- `case-study-kickoff.md`: Copy-paste when case study materials arrive
- `mock-interview.md`: Copy-paste to start mock practice (behavioral/technical/roleplay/walkthrough modes)

`[17:55] ARCHITECTURE` — Created trace logging system (this file) with instructions in CLAUDE.md for continuous logging. Backfilled all actions from today's sessions.

---

## 2026-03-31

### Session 3: Case Study Execution — Aurora Industrial Systems

`[Session Start] CASE-STUDY` — Received case study materials from Ramp. Aurora Industrial Systems: 260-employee industrial tech company, Denver HQ, P2P transformation. Interviewer: Jordan Moore (roleplaying Controller + Head of IT). Interview: Monday April 7. Will has Ramp demo access. Prior rounds complete.

`[+5m] ANALYSIS` — Built comprehensive case study analysis (`prep/04-case-study-analysis.md`). Mapped all 12 pain points to Ramp capabilities and Aurora's 4 goals. Identified 9 discovery gaps the AE notes don't cover. Mapped 6 evaluation criteria to specific session moments. Flagged 7 Enterprise-level signals to weave in. Designed session timing guardrails.

`[+10m] TECHNICAL` — Researched Ramp Developer API docs (docs.ramp.com) via web crawl. Documented all P2P-relevant endpoints: transactions, bills, purchase orders, vendors, GL accounts, cards, webhooks. Mapped authentication model (OAuth 2.0 Client Credentials), scopes, rate limits (200/10s), pagination, batch capabilities, accounting sync pattern.

`[+15m] TECHNICAL` — Created API data flow diagram (`case-study/technical/api-data-flow.md`). Full architecture: ERP ↔ Middleware ↔ Ramp API. Mapped data direction (what flows in vs out), authentication model, webhook event types, sync pattern, middleware options (custom vs iPaaS), implementation phases, and IT-specific talking points. Includes specific endpoints and rate limit analysis for Aurora's volume.

`[+15m] RESEARCH` — Dispatched prospect-researcher agent to build Aurora Industrial Systems profile. Since Aurora is fictional, agent researches similar real companies (Denver industrial tech, ~260 employees) for realistic context. Building stakeholder profiles, industry pain points, competitive context, and discovery questions.

`[+25m] RESEARCH` — Completed prospect profile for Aurora Industrial Systems (`case-study/research/prospect-profile.md`). 8-section document built from 11 web research queries across: Colorado industrial landscape, mid-market manufacturing spend benchmarks ($50M-$120M est. revenue, $30M-$70M spend), ERP market analysis (Acumatica/SYSPRO/Epicor most likely), Expensify limitations driving switch, controller/CFO/AP/IT stakeholder psychology, AP automation ROI ($57K-$79K processing savings), manufacturing procurement pain points (2-5% maverick spend = $600K-$3.5M waste), competitive landscape (Ramp vs Airbase vs Brex vs Coupa vs BILL), and 7 surgical discovery questions for the first 5-10 minutes. Key insight: Aurora is at the classic "informal-to-structured" inflection point — this is a platform play, not a point solution deal.

### Session 3: ROI Model + Solution + Deliverables

`[09:00] CASE-STUDY` — Built comprehensive ROI model for Aurora Industrial Systems (`case-study/solution/roi-model.md`). 10-section document with fully defensible math: assumptions table, hard dollar savings ($441K-$603K conservative-to-expected), soft dollar savings ($217K), risk reduction ($10K quantified + qualitative), growth enablement (Canadian expansion), TCO analysis ($32K Year 1), payback summary (18 days conservative), sensitivity analysis (9x ROI even in worst case), and presenter notes by stakeholder. Conservative methodology throughout — low-end ranges, explicit exclusions, sensitivity-tested.

`[+25m] CASE-STUDY` — Built P2P solution design (`case-study/solution/p2p-workflow-design.md`). 5 Tell-Show-Tell episodes covering structured intake, flexible fulfillment (card vs PO), Bill Pay with 3-way matching, visibility/budget control, and multi-currency expansion. Current→future state mapping, 3-phase implementation (8 weeks), adoption strategy, objection responses.

`[+30m] STRATEGY` — Created roleplay prep (`prep/07-roleplay-prep.md`). Both Jordan Moore personas profiled (Controller + IT). 10+ tough Q&As with scripted responses. Composure tactics, persona transition cues, discovery recovery plays, closing framework.

`[+40m] WRITING` — Created full 45-minute presentation script (`case-study/deliverables/presentation-script.md`). Timed talk track: opening → discovery → 5 demo episodes → API data flow → value close. Demo click path per episode. Timing guardrails. "Things to never do" checklist.

---

## 2026-04-01

### Session 4: Accounting Knowledge Graph

`[09:00] ARCHITECTURE` — Planned Ars Contexta knowledge graph installation for corporate accounting domain fluency. Chose atomic note structure with semantic search for rapid concept retrieval.

`[09:10] TECHNICAL` — Installed prerequisites and created vault directory with semantic search capabilities.

`[09:15] CASE-STUDY` — Seeded 6-domain accounting knowledge graph (29 atomic notes):
- **Domain 1: GL** (7 notes) — General Ledger, debits/credits, journal entries, trial balance, subledgers, accounting equation, GL coding in practice
- **Domain 2: CoA** (4 notes) — Chart of Accounts overview, departments/cost centers, classes/segments, committed vs actual spend
- **Domain 3: AP** (6 notes) — Full AP lifecycle (10-step), three-way matching, payment terms/discounts, vendor management, PO process, accrual vs cash
- **Domain 4: Close** (4 notes) — Month-end close 12-step process, close calendar, financial statements, internal controls
- **Domain 5: Reconciliation** (3 notes) — Overview with all types, bank reconciliation, credit card reconciliation
- **Domain 6: People** (5 notes) — Controller role, CFO role, AP clerk reality, AP manager reality, finance team growth stages

`[09:45] ARCHITECTURE` — Built 5 Maps of Content (MOCs) connecting notes across domains:
1. Month-End Close — connects GL, reconciliation, adjustments, financial statements
2. AP Lifecycle — end-to-end invoice journey with PO vs non-PO paths
3. Chart of Accounts — structure, dimensions, design decisions, integration angle
4. Reconciliation — all types, common causes, continuous close ideal
5. Controller's Week — what a Controller touches Mon-Fri mapped to vault notes

`[09:50] TECHNICAL` — Configured semantic search: indexed 29 notes + 5 MOCs (34 documents, 51 embedding chunks). Verified with query "what happens when an invoice arrives at a mid-market company" — returned 5 relevant results with 93% top score (three-way matching note). Semantic search operational.

---

### Session 5: Unified Root Workspace

`[14:30] ARCHITECTURE` — Integrated accounting knowledge vault into root workspace. Deep-explored all three child directories. Updated root CLAUDE.md: added vault to architecture diagram, routing table, cross-workspace flow section (LEARN→APPLY→PRACTICE), ground rules, full skills reference. Updated AGENTS.md with vault routing.

### Session 6: P2P Study + Teach-Back Skill

`[15:00] CASE-STUDY` — Created P2P Procure-to-Pay flowchart in FigJam using Mermaid diagram generation. 14-step flow from need identification through reconciliation. Highlighted three-way match as critical control point (orange), exception handling path (red), and reconciliation close (green). Opened in browser for study.

`[15:15] ARCHITECTURE` — Designed and built `/teach-back` skill (`.claude/skills/teach-back/SKILL.md`). 4 learning modes: teach-back (explain concept, get scored), quiz-me (vault picks concept), scenario (prospect roleplay), rapid-fire (30-second checks). Scoring rubric calibrated to buyer credibility, not academic correctness. Vault integration reads accounting notes for validation.

---

## 2026-04-02

### Session 7: Readiness Planning

`[afternoon] ANALYSIS` — Analyzed case study materials to identify 9 concepts needed beyond P2P understanding. Prioritized by interview impact: 3 critical (three-way matching, CoA, month-end close), 2 high (committed vs actual spend, GL coding), 2 high-technical (OAuth 2.0, webhooks), 2 medium-business (platform framing, phased rollout). Mapped each to existing vault notes and study methods.

`[afternoon] STRATEGY` — Built comprehensive 5-day readiness plan (`prep/08-readiness-plan.md`). Four workstreams: concept fluency (9 concepts with teach-back verification targets), demo environment prep (8 sandbox configuration tasks), presentation rehearsal (7 practice activities including 2 timed dry runs), and day-of checklist (6 items).

### Session 8: Ramp Developer Tools Setup

`[afternoon] TECHNICAL` — Researched all 3 Ramp developer tools (CLI, Ramp MCP, Developer MCP) via GitHub repos, docs.ramp.com/llms-full.txt, and llms-guides. Mapped each tool's purpose: CLI = terminal commands for account data (read+write), Ramp MCP = SQLite-based SQL interface for Claude to query account data (read-only), Developer MCP = API docs + endpoint schema introspection (read-only).

`[afternoon] TECHNICAL` — Installed Ramp CLI. Configured both MCPs in Claude Code: Developer MCP and Ramp MCP.

---

## 2026-04-04

### Session 9: Concept Fluency — P2P Deep Dive + Rapid Fire

`[session] MOCK` — Deep concept study session covering 8 accounting/P2P concepts adapted to Aurora's case study: three-way matching, committed vs actual spend, GL coding, month-end close, accruals vs AP, multi-currency/FX, audit trails, encumbrance accounting. Interactive Q&A format with explanations and corrections.

`[session] CASE-STUDY` — Created two new case study artifacts:
- `case-study/research/discovery-questions.md` — 9 prioritized discovery questions with mirror-back technique for GL coding workflow
- `case-study/research/pain-points-ammo.md` — Pain points and talk track lines organized by concept area (8 sections), mapped to demo episodes. Includes memorizable 7-step close sequence.

`[session] MOCK` — Teach-back rapid fire: 6 questions on Aurora P2P concepts. Round 1: 3/6 hits. Gaps: jumped to solutions before diagnosing (three-way matching), missed GL coding consequence chain, incomplete close steps. Round 2 (partials only): 3/3 hits. Key unlock: diagnose via questions before prescribing — Challenger methodology clicked.

### Session 10: Slides, Postman, API Demo

`[session] CASE-STUDY` — Built 15-slide Aurora presentation in Google Slides via Slides API. All editable text, speaker notes as bullet-point memory aids. Used Ramp branded template. Created `/gslides-builder` skill capturing the full workflow.

`[session] TECHNICAL` — Built Postman collection for API demo (4 folders): Auth (POST /developer/v1/token), Data OUT (GETs for transactions/bills/vendors/reimbursements with sync_ready filters), Data IN (POSTs for accounting/accounts and vendors), Webhooks (GET + pre-staged POST). Resolved OAuth scope issue — Ramp requires explicit `scope` parameter on token request. All endpoints returning 200 against demo-api.ramp.com sandbox.

`[session] ANALYSIS` — Identified wrong-priority API recommendation (POST-heavy when case study asks about data extraction/GETs). Corrected collection to lead with GETs matching the case study brief.

### Session 11: FigJam Diagrams — Strategic Planning + Execution

`[session] STRATEGY` — Analyzed diagram strategy for case study: what to build, what to skip, how diagrams serve different audiences. Decision: 2 new diagrams (Aurora P2P current→future state, Integration Architecture), keep existing generic P2P as reference. Separated business process from technical architecture (Controller audience vs IT audience).

`[session] CASE-STUDY` — Generated 2 FigJam diagrams via Figma MCP (Mermaid.js):
1. **Aurora P2P: Current State vs Future State** — Two parallel tracks with color-coded pain callouts (red) and gain callouts (green/blue). Maps to 5 demo episodes.
2. **Integration Architecture: Ramp API to Aurora ERP** — Three-column data flow (ERP ← Middleware → Ramp) showing GETs (blue), POSTs (green), webhooks (yellow). Maps directly to Postman collection.

### Session 12: Demo Cheat Cards + Export Bridge

`[session] CASE-STUDY` — Built Tell-Show-Tell cheat cards for all 6 case study demo requirements. Bullet-point memory aids (not scripts) mapped to value anchors: Predictability, Budget Accountability, Reduced AP Workload, Canadian Expansion Readiness. Each card: Opening Tell bullets, click path reminders, sprinkle benefits, Closing Tell + Key Operational Impact.

`[session] CASE-STUDY` — Added "clean export" bridge moment to Episode 3 of presentation script. After payment execution → show accounting sync status (synced/pending/failed) → bridge line "let me show you what's happening under the hood" → transition to API architecture segment.

`[session] ANALYSIS` — Mapped all 6 case study bullets + 2 sub-bullets to existing demo episodes. Confirmed full coverage.

### Session 13: Readiness Review + ROI Alignment + Concept Fluency

`[session] REVIEW` — Full readiness assessment across all deliverables (presentation script, cheat cards, ROI model, API architecture, discovery questions, pain points ammo, solution design). Identified strengths (P2P narrative, CFO-defensible ROI, technical depth, TST framework) and gaps (ROI number mismatch, concept fluency gaps).

`[session] CASE-STUDY` — Fixed ROI number alignment between presentation script and ROI model. Script said "$400K-$600K" but model shows $441K conservative / $603K expected hard dollar. Updated script to "north of $400K hard dollar, closer to $600K at expected rates" + added sensitivity anchor.

`[session] CASE-STUDY` — Added API & Data Extraction cheat card. Was the only presentation segment without one. Covers: architecture diagram, data direction (GET/POST), OAuth 2.0, webhooks + polling hybrid, volume feasibility, middleware recommendation (dev vs iPaaS).

`[session] MOCK` — Teach-back drill on concept fluency: webhooks + middleware, platform vs point solution, phased rollout. All scored above target. Key findings: (1) webhooks answer was correctly scoped to the question asked — don't over-volunteer unprompted; (2) platform argument is sharpest when anchored in 3-way matching requiring single system; (3) phased rollout needs specific timelines and employee win to counter "overwhelm" fear.

---

## Summary Stats

| Metric | Value |
|--------|-------|
| **Sessions** | 13 |
| **Research sources consulted** | 25+ (web search, Ramp.com, case studies, release notes, industry benchmarks) |
| **Skills adapted from prior role** | 5 |
| **Skills created from scratch** | 4 |
| **Agents created** | 3 |
| **Files created** | 62 (27 case study + 35 knowledge vault) |
| **Knowledge graph notes** | 29 atomic notes across 6 domains + 5 MOCs |
| **Diagrams created** | 3 (generic P2P, Aurora current→future, integration architecture) |
| **Prompt templates created** | 3 |
| **ROI models built** | 1 (10 sections, sensitivity-tested) |
| **Semantic search** | 51 embedding chunks indexed |
