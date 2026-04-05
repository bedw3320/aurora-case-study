# Aurora Industrial Systems — Ramp Case Study

Case study preparation for a Ramp Solutions Consultant interview. Aurora Industrial Systems is a 260-employee industrial technology company looking to modernize their Procure-to-Pay workflow.

This repository documents the research, solution design, technical validation, and AI-assisted methodology used to prepare a 45-minute working session.

## Workspace

```
case-study/
├── research/          Prospect profile, discovery questions, pain point analysis
├── solution/          P2P workflow design (5 episodes), ROI model (sensitivity-tested)
└── technical/         API data flow architecture (ERP ↔ Middleware ↔ Ramp)

postman/collections/   Ramp API collection — auth, data extraction, webhooks

.claude/               AI skills and agents powering the workflow
├── skills/            Discovery, solution design, teach-back methodology
└── agents/            Prospect researcher, solution architect
```

## Case Study Scope

| Area | What's Covered |
|------|---------------|
| **Discovery** | 9 prioritized questions, mirror-back technique, pain point mapping |
| **Solution Design** | 5-episode Tell-Show-Tell demo: intake → fulfillment → bill pay → visibility → expansion |
| **ROI Model** | $441K conservative / $603K expected hard dollar savings, 14-18 day payback, 9x worst-case ROI |
| **API Architecture** | OAuth 2.0 client credentials, webhook + polling hybrid, middleware recommendations |
| **Technical Validation** | Postman collection with all endpoints tested against Ramp sandbox (demo-api.ramp.com) |

## AI Methodology

This case study was built using Claude Code as a core workflow tool — not just for writing, but for research, architecture, domain learning, and iterative refinement.

See [`trace-log.md`](trace-log.md) for the full session-by-session log of how AI was used across 13 working sessions.

Highlights:
- **Research agents** dispatched to build prospect profiles from 11 web queries
- **Knowledge graph** of 29 atomic accounting notes across 6 domains, with semantic search
- **Custom skills** for discovery frameworks, solution design patterns, and concept fluency drilling
- **Postman collection** built and validated against Ramp's sandbox API
- **FigJam diagrams** generated via Figma MCP (current→future state, integration architecture)

## Key Artifacts

- [Presentation Deck](https://docs.google.com/presentation/d/1Mcqn1G0ZlsSZjd9CuiHlXH4usWiw-IEmPLgjCgTIuDw/edit?usp=sharing) — 15 slides, Google Slides
- [Aurora P2P: Current State vs Future State](https://www.figma.com/board/ve3UmVmmt4UuadlQkrH9WX/Aurora-P2P--Current-State-vs-Future-State) — FigJam
- [Integration Architecture: Ramp API to Aurora ERP](https://www.figma.com/board/vUdgDH31sQhYJVpWToebcv/Integration-Architecture--Ramp-API-to-Aurora-ERP) — FigJam
