# AtlasDesk — Maturity Assessment & Go-To-Market Plan (V1.0)

> **Venture Home:** [`AtlasHub-Si/Atlas-Intelligence#23`](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/23) (*AI-Native Business Administration*)  
> **Discovery & Solution Engine:** [`AtlasHub-Si/Atlas-Intelligence#3`](https://github.com/AtlasHub-Si/Atlas-Intelligence/issues/3) (*ATLAS PSI — AI Revenue & Sales Operations*)  
> **Related Design Track:** `AD-DESIGN-001` (*AtlasDesk Brushed Steel* + `tubes-interactive-background` Gateway)

---

## 1. Honest Commercial Readiness Matrix

| Capability | Current Status | Blocks Pilot Client (1–5)? | Blocks Broad Self-Serve SaaS? |
| :--- | :--- | :---: | :---: |
| **Core CRM, Pipelines, Catalog, Google Calendar, Resend SMTP, RLS** | **LIVE (`PASS`)** | No | No |
| **AtlasDesk ↔ AtlasBot MCP Bridge (`/api/mcp`, least-privilege)** | **LIVE (`PASS`)** | No | No |
| **Commercial License Compliance (`MIT` + `Apache-2.0`)** | **Verified (`PASS`)** | No | No |
| **Full Rebranding + `AtlasDesk Brushed Steel` Theme + Own Docker Image** | **In Visual Lab (`AD-DESIGN-001`)** | Recommended | **Yes** |
| **Multi-Language (`EN` activation + `FR` catalog)** | **Pending fork build** | For EN/FR clients | **Yes** |
| **Validated WhatsApp Channel (Meta Cloud API or isolated WAHA)** | **Placeholder (Phase 1 off)** | **Yes** (if requested) | **Yes** |
| **1-Command Suite Bundle (`docker-compose.suite.yml` + SSH Provisioner)** | **Documented** | No (assisted deploy) | **Yes** |
| **Pillar 3 — Enterprise Second Brain (GBrain / Obsidian Vault / RAG)** | **Architecture (V1.1)** | No (Upsell) | No |
| **Automated SaaS Billing (Stripe / Asaas)** | **Future milestone** | No (Manual invoice) | **Yes** |

**Verdict:** Ready today for **assisted pilot deployments (1–5 B2B clients)** once `AD-DESIGN-001` visual validation + 1 WhatsApp test channel are completed; **2–3 short sprints** away from broad SaaS launch.

---

## 2. Concrete Execution Roadmap (Sprints 1–4)

- **Sprint 1 — Internal Dogfooding (`PSI-001`, Active Now):**
  - Validate real daily CRM usage by `ATLAS PSI` (`psi-intelligence` pipeline via MCP), measure LiteLLM Virtual Key spend (`AtlasBot-PSI-P1` vs. `AtlasDesk-SaaS`), and log operational friction.
- **Sprint 2 — Rebranding, `AD-DESIGN-001` & Multi-Language (`EN`/`FR`):**
  - Validate the isolated `AtlasDesk Brushed Steel` visual lab (Midnight/Pearl + local `threejs-components` 3D Gateway).
  - Register `AtlasDesk Brushed Steel` in the native template/theme catalog (`APP_TEMA_DA_PLATAFORMA`), activate `EN`, generate/validate `FR`, and publish our own Docker image (`ghcr.io/atlashub-si/atlas-desk`).
- **Sprint 3 — Channels, 1-Command Suite & Demo Tenant:**
  - Validate 1 live WhatsApp channel (Meta Cloud API or isolated WAHA).
  - Package `deploy/suite/docker-compose.suite.yml` (`AtlasDesk` + `AtlasBot` sidecar) and dry-run 1 clean VPS deployment via the internal SSH Provisioner Agent.
  - Prepare an isolated synthetic demo tenant + 90s walkthrough for future sales.
- **Sprint 4 — Pillar 3 (Second Brain V1.1) & Billing:**
  - Connect tenant-isolated Knowledge Vaults (`Obsidian` / `GBrain` / RAG) to both `AtlasDesk` and `AtlasBot`, followed by Stripe/Asaas billing for self-serve SaaS.

---

## 3. Commercial Packaging (Simple Value Proposition)

1. **`AtlasDesk Core` (SaaS or Dedicated VPS)** — *SMBs*
   - Omnichannel CRM, pipelines, Google Calendar, Service Catalog, and 24/7 customer-facing AI concierge.
2. **`AtlasDesk Pro — Business Suite` (`AtlasDesk` + `AtlasBot` via MCP)** — *B2B, Clinics, Real Estate, Industry*
   - Everything in Core + autonomous back-office agent team (research, audits, proposals, follow-ups, reporting) writing directly into CRM.
3. **`AtlasDesk Enterprise — Empresa Aumentada` (Core + Agents + Second Brain)** — *Larger / Regulated Ops*
   - Dedicated VPS/On-Prem infrastructure + tenant-isolated institutional memory (SOPs, contracts, dossiers) + strict governance and AI budget caps.

---

## 4. Parallel Demand Generation — AtlasClub Editorial Series ("AtlasDesk")

While Sprints 1–3 harden the product, **`AtlasClub Operations`** runs a parallel PT/FR editorial series (*"AtlasDesk — A Empresa Aumentada na Prática"*, Episodes 01–05) on `club.atlashub.si` plus approval-gated social cutdowns (`9:16` / `4:5` via `atlas-media-worker`), building organic authority ahead of Sales Phase 2.
