### Hi, I'm Jalen — Full-Stack & Applied-AI Engineer

I build full-stack TypeScript on Cloudflare's edge and the practical infrastructure *around* LLM apps — per-model cost attribution, content-generation pipelines, and evaluated extraction. Six years operating a field business (roofing & insurance restoration) before I moved into software, so every system I build has a real workflow behind the "why."

**Live products I ship and maintain**
- [ImpactIQ](https://impactiq.us) — storm-restoration CRM in daily production use by a field sales team. Canvassing, leads, scheduling, deal stages, claims. TypeScript + React + Cloudflare Workers + D1.
- [Insurtech System](https://insurtech-beta.com) — insurance-restoration claims & estimate-review workflows over a knowledge base of estimates, building codes, and supplement arguments.
- [Ward Tech Systems](https://wardtechsystems.com) — the studio these ship under · [Résumé](https://builtbyai.github.io/resume-site/)

### Selected open-source projects

| Project | What it is |
|---|---|
| **[llm-gateway](https://github.com/builtbyai/llm-gateway)** | Multi-provider (Anthropic / OpenAI / Ollama) **cache-aware** LLM cost attribution — append-only ledger, **versioned pricing**, and **per-record rate provenance** so any historical cost is reconstructable. Separates cache-creation from cache-read (the detail most trackers get 5–10× wrong). Typechecked, 36 tests, CI. |
| **[content-studio](https://github.com/builtbyai/content-studio)** | Cloudflare-native AI content pipeline: brief → generate → automated quality review → schedule, on Workers / D1 / R2 / AI Gateway. |
| **[brand-app](https://github.com/builtbyai/brand-app)** | Cloudflare edge multi-agent studio — Workers AI, Vectorize, RAG over a brand vault, Queues + Durable Objects, a Hono API. |
| **[workflow-orchestrator](https://github.com/builtbyai/workflow-orchestrator)** | Python ingestion→analysis pipeline for insurance-supplement triage, with a golden-set eval harness and a written failure taxonomy. |
| **[capability-library](https://github.com/builtbyai/capability-library)** | Contract-first TypeScript monorepo — a validated registry of full-stack "capabilities" (browser terminal over node-pty + a Durable Object relay; an S3→R2 import pipeline). |
| **[claims-dashboard](https://github.com/builtbyai/claims-dashboard)** | Full-stack insurance-supplement operations dashboard — Kanban workflow, Socket.IO real-time, OCR/PDF supplement detection, CRM sync. |
| **[structure](https://github.com/builtbyai/structure)** | Extensible TypeScript CLI framework with a provider-agnostic AI layer (Anthropic / OpenAI / Ollama) and a cache-aware cost-attribution ledger. |

**More:** [finance-suite](https://github.com/builtbyai/finance-suite) (double-entry ledger, Flask+React) · [sms-relay-suite](https://github.com/builtbyai/sms-relay-suite) · [visual-workflow-builder](https://github.com/builtbyai/visual-workflow-builder) · [system-dashboard](https://github.com/builtbyai/system-dashboard) · [system-monitor](https://github.com/builtbyai/system-monitor) · [dc-document-kit](https://github.com/builtbyai/dc-document-kit) · [appointment-scheduler](https://github.com/builtbyai/appointment-scheduler) · [wardtech-site](https://github.com/builtbyai/wardtech-site) · [documentation-kit](https://github.com/builtbyai/documentation-kit)

**Stack I reach for**
- **Frontend** — TypeScript, React, Vite, Tailwind
- **Backend** — Node.js, Cloudflare Workers, Durable Objects, Queues, Hono, Express; Python (Flask)
- **Data** — SQL (Cloudflare D1, SQLite, Postgres), R2, KV, Drizzle, Vectorize
- **AI/LLM** — provider routing (Anthropic / OpenAI / Ollama), per-model cost attribution, evals + golden sets, RAG, Workers AI + AI Gateway
- **Infra** — GitHub Actions CI, Cloudflare Pages, Wrangler, Docker, Linux

**Domain**
Six years in roofing and insurance restoration — PM → director of operations → operator — before I started shipping the software. Every feature I build has a real field team behind the "why."

**Open to**
Full-Stack Engineer · Applied-AI Engineer · Backend Engineer roles. Full-time or contract. Remote or DFW.
[support@wardtechsystems.com](mailto:support@wardtechsystems.com) · [LinkedIn](https://linkedin.com/in/jalen-ward-tx) · [Résumé](https://builtbyai.github.io/resume-site/)
