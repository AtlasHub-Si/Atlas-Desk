# AtlasDesk — Product Vision, 3-Pillar Architecture & Venture Alignment

> **Status:** Active Product Blueprint (V1.0)  
> **Repository Home:** `AtlasHub-Si/Atlas-Desk`  
> **Venture / Discovery Alignment:**  
> - **Product Venture:** [`AtlasHub-Si/Atlas-Intelligence#23`](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/23) — *AI-Native Business Administration*  
> - **Commercial & Discovery Engine:** [`AtlasHub-Si/Atlas-Intelligence#3`](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/3) — *AI Revenue & Sales Operations (ATLAS PSI)*  
> - **Agentic Workforce Layer:** [`AtlasHub-Si/Atlas-Intelligence#8`](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/8) — *Agentic Workforce Infrastructure (AtlasBot)*

---

## 1. Strategic Positioning: Why AtlasDesk Is Not "Just a CRM"

Upstream `DeskcommCRM` (MIT) is an open-source WhatsApp + Sales CRM with customer-facing AI agents.  
**AtlasDesk** elevates this foundation into an **AI-Native Business Operating Portal** — a unified management, operations, and intelligence workspace for a company or isolated project, built on **3 decoupled pillars** delivered as **one cohesive product**:

1. **Pillar 1 — Operational & Commercial Core (`AtlasDesk` App, MIT Foundation)**
   - Single source of truth for contacts, companies, CRM pipelines, omnichannel customer service (WhatsApp, website chat, email), Google Calendar scheduling, service catalog, proposals, and multi-tenant administration.
   - **Mandatory Rebranding:** Full visual & brand adaptation to `AtlasDesk` (preserving upstream MIT `LICENSE` and original copyright notice per `LICENSE` and `LEGAL.md`).
   - **Design & Language Track:** Modular visual overlay theme (inspired by `superdesign.dev` / `Atlas-Design`) + multi-language support (`PT-BR`, `PT-PT`, `ES`, `EN` activation from existing catalog, and `FR` translation catalog).

2. **Pillar 2 — Back-Office Multi-Agent Engine (`AtlasBot`, Apache-2.0 Sidecar)**
   - Specialized autonomous teams (e.g., **PSI** — discovery, research, audits, solution architecture, rapid prototyping; or client-specific ops/finance/marketing teams) executing background work that front-office CRM chatbots cannot do.
   - Connected natively to `AtlasDesk` through **MCP (`/api/mcp`)** and **Webhooks (`/app/webhooks`)** using least-privilege scoped API tokens (`role:manager`, `actor:ai_agent`, outbound sending blocked unless explicitly authorized).

3. **Pillar 3 — Enterprise Second Brain (`Knowledge Core` — GBrain / Obsidian Vault / RAG)**
   - Persistent, structured institutional memory per company or isolated project (SOPs, contracts, client dossiers, meeting notes, decisions, playbooks).
   - Shared read/write layer (strictly tenant-isolated) accessible by both **AtlasDesk** customer-facing agents (RAG/Knowledge Base) and **AtlasBot** back-office agents (MCP/Vault).

---

## 2. How AtlasDesk Relates to PSI (No Confusion Across Teams)

- **AtlasDesk (`Issue #23`)** is **a core AtlasHub Venture / Product** (what we use internally AND commercialize as SaaS or dedicated client deployments).
- **ATLAS PSI (`Issue #3`)** is **AtlasHub's Commercial Discovery, Audit & Solution Intelligence Engine** — it uses `AtlasDesk` as its single source of truth CRM, AND it researches prospects, audits their digital maturity, designs solutions, and feeds future sales for **all** AtlasHub offerings (Websites via `Atlas-Design`, `AtlasDesk` Business Portal deployments, AI Agents, and Automation Workflows).

---

## 3. Anti-Monolith Architecture & Weekly Upstream Sync Policy

To prevent building an unmaintainable monolith while keeping **one single product repository (`AtlasHub-Si/Atlas-Desk`)**:

- **Never merge `AtlasBot` or `Second Brain` source code into the Next.js CRM codebase.**
- Keep custom changes in `AtlasHub-Si/Atlas-Desk` isolated to a thin overlay:
  - `docs/atlas/` — Product vision, architecture, client onboarding, and deployment runbooks.
  - `deploy/suite/` — Modular Docker Compose bundle (`AtlasDesk` + optional `AtlasBot` sidecar + optional `Second Brain` connector).
  - Thin UI/i18n overlay — `atlas-theme.css`, branding tokens, `EN`/`FR` language registration, and portal navigation links.
- **Weekly Surgical Sync:** Once per week, run `git fetch upstream`, review security fixes and new CRM/MCP features from `melgarafael/DeskcommCRM`, selectively merge/cherry-pick, run automated smoke tests, and publish our own `AtlasDesk` Docker image.

---

## 4. Licensing & Commercial Redistribution Compliance

- **`AtlasDesk` (derived from `DeskcommCRM` — MIT License):** Commercial use, modification, SaaS hosting, white-labeling, and redistribution are **fully permitted**, provided the original `LICENSE` file and copyright notice (`Copyright (c) 2026 Rafael Melgaço`) remain intact in all distributions.
- **`AtlasBot` (derived from `openmausbot` — Apache-2.0 License):** Commercial use and redistribution are **fully permitted**, preserving `LICENSE`, `NOTICE`, and attribution of modifications.
- **Privacy Firewall:** Private client/prospect lists (e.g., CDL Anápolis, enriched lead sheets) are **strictly prohibited** in any GitHub repository and must reside exclusively in encrypted/restricted (`0600`/`0400`) runtime workspaces or tenant-isolated databases.
