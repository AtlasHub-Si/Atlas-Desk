# Atlas Business Suite — Blueprint de Arquitetura e Implementação em Clientes
**Produto:** `AtlasDesk` (Front-Office CRM + IA) + `AtlasBot` (Back-Office Multiagente via MCP)  
**Estado:** V1.0 — Em validação interna com a equipa **ATLAS PSI (Fase 1)**  
**Licenciamento:** `AtlasDesk` (base `DeskcommCRM`, MIT — preservar `LICENSE` e aviso de copyright de Rafael Melgaço) + `AtlasBot` (base `openmausbot`, Apache-2.0 — preservar `LICENSE` e `NOTICE`). Redistribuição e exploração comercial **100% permitidas**.

---

## 1. Visão do Produto (Sinergia AtlasDesk ↔ AtlasBot)

```mermaid
flowchart LR
  subgraph ClientFront["Front-Office — AtlasDesk (Fonte Única da Verdade)"]
    CRM["CRM & Funis"]
    Channels["WhatsApp / Chat / Google Agenda"]
    FrontAI["Agentes IA de Atendimento"]
    MCP["API REST + MCP Server (/api/mcp)"]
    Hooks["Webhooks (/app/webhooks)"]
  end

  subgraph BackOffice["Back-Office — AtlasBot (Equipa Multiagente)"]
    Lead["Agente Coordenador"]
    Research["Pesquisa & Auditoria"]
    Architect["Arquitetura & Propostas"]
    Proto["Protótipos / Mídia"]
  end

  subgraph Infra["AtlasInfra (Isolado por Cliente)"]
    LiteLLM["LiteLLM Gateway (Virtual Key + Teto de Custo)"]
    DB["Supabase Cloud / Postgres"]
  end

  Lead <-->|"Bearer Token Scoped (MCP)"| MCP
  Hooks -->|"Eventos de Funil"| Lead
  CRM <--> DB
  FrontAI --> LiteLLM
  BackOffice --> LiteLLM
```

- **AtlasDesk (Linha de Frente):** CRM, histórico de contactos, funis comerciais, atendimento WhatsApp/site, agendamento Google Calendar, catálogo de serviços e propostas.
- **AtlasBot (Cérebro de Back-Office):** Equipas especializadas (prospeção, auditoria técnica, elaboração de dossiês/propostas, protótipos e relatórios) que leem e atualizam o AtlasDesk via **MCP** com princípio de menor privilégio (ex.: sem permissão de envio outbound quando em modo consultivo/Fase 1).
- **Manutenção do Fork (`AtlasHub-Si/Atlas-Desk`):**
  - Todas as customizações ficam isoladas numa **camada fina de overlay**: tema visual (`atlas-theme.css` inspirado em `superdesign.dev` / `sergiomonteiro-atlas/design-prompts`), ativação de `EN` + catálogo `FR` (`lib/i18n/`), e imagem Docker própria.
  - **Cadência semanal cirúrgica:** `git fetch upstream` → revisão de changelog/segurança → `merge` ou `cherry-pick` seletivo → testes de smoke → novo release.

---

## 2. Fase 0 — Modelos de Infraestrutura & Hospedagem (Escolha do Cliente)

Antes de qualquer instalação, o cliente escolhe um dos **4 modelos comerciais**:

| Modelo | Onde corre | Ideal para | Tempo de ativação | Isolamento |
| :--- | :--- | :--- | :--- | :--- |
| **0A — SaaS Multi-Tenant** (`desk.atlashub.si`) | Cloud AtlasHub | PMEs, entrada rápida, testes piloto | **< 15 min** | Lógico (RLS Supabase + Virtual Key dedicada) |
| **0B — VPS Dedicada Gerida pela AtlasHub** | AWS / Hetzner / Hostinger / GCP (conta AtlasHub) | Empresas B2B que querem domínio próprio (`crm.cliente.com`) e SLA gerido | **1–2 horas** | Físico/VM + DB dedicada + chave IA dedicada |
| **0C — VPS Própria ou Parceiro Assistido (BYO-VPS)** | Conta do cliente (Hostinger, HostGator, AWS, Google Cloud) com acompanhamento AtlasHub | Clientes que querem faturação direta da infra ou programa de afiliados/parceiros | **2–4 horas** | Total na conta do cliente |
| **0D — Local / On-Premises** | Mini-PC ou servidor interno do cliente (Docker + Cloudflare Tunnel / Tailscale) | Clínicas, advocacia ou empresas com requisito estrito de dados locais (zero portas abertas) | **Meio dia** | Total on-prem |

### Dimensionamento Mínimo Recomendado (Modelos 0B / 0C / 0D)
- **Apenas AtlasDesk (com Supabase Cloud externo):** 2 vCPU · 2–4 GB RAM · 30 GB SSD.
- **AtlasDesk + AtlasBot (equipa de 3–5 agentes):** 2 vCPU · 4–8 GB RAM · 50–80 GB SSD + Swap 4 GB.
- **Com Media Worker (FFmpeg) ou Playwright/Scraping pesado:** 4 vCPU · 8 GB RAM · 80+ GB SSD.

---

## 3. Fase 1 — Questionário de Onboarding do Cliente (Blueprint Input)

Nenhuma instalação começa sem o **Blueprint Validado** (`client_blueprint.yaml`), preenchido a partir deste questionário estruturado:

1. **Identidade & Idiomas:** Nome da empresa, domínio/subdomínio (`crm.cliente.com`), idiomas ativos (`PT-BR`, `PT-PT`, `ES`, `EN`, `FR`), paleta/estilo visual escolhido (`superdesign.dev` / `design-prompts`), logo claro/escuro e favicon.
2. **Modelo de Infra (Fase 0):** Escolha `0A` / `0B` / `0C` / `0D`, acesso DNS (Cloudflare/Registar), e (para `0C`/`0D`) acesso SSH temporário com chave pública da AtlasHub.
3. **E-mail & Autenticação:** Domínio verificado no Resend/SMTP, e-mail remetente (`noreply@cliente.com`), ativar ou não Login com Google + Google Agenda.
4. **Estrutura Comercial (AtlasDesk):**
   - Funis e etapas desejadas (ex.: Vendas B2B, Prospeção PSI, Pós-Venda).
   - Módulos opcionais a ativar (`Catálogo de serviços`, `Lista de espera`, `Cadências de e-mail`, `Honorários`, `Comandas`, `Ouvidoria`, `Amigo`).
   - Canais ativos (Chat no site, WhatsApp oficial/WAHA, Formulários/Webhooks).
5. **Equipa de Agentes (AtlasBot — se contratado):**
   - Quais funções de back-office (ex.: Pesquisa, Auditoria, Propostas, Relatórios).
   - **Limites de autonomia (Guardrails):** leitura/escrita no CRM permitida? Envio externo bloqueado ou mediante aprovação humana?
   - **Orçamento mensal de IA:** teto da Virtual Key LiteLLM (ex.: \$25, \$50, \$150/mês) ou BYOK.
6. **Conformidade (LGPD / GDPR):** Política de privacidade, DPO, retenção de dados e consentimento.

---

## 4. Fase 2 — Estratégia de Instalação: Agente Interno de Deploy (via SSH)

> [!IMPORTANT]
> **Decisão Arquitetural:** Em vez de instalar um agente administrador dentro do servidor do cliente logo no início, a implementação é executada por um **Agente de Deploy Interno da AtlasHub** (*Atlas Provisioner*), pré-treinado e auditado, que lê o `client_blueprint.yaml` validado e liga-se à VPS de destino via **SSH temporário com chave dedicada** (revogada após o handover).

**Porquê este modelo é superior:**
- **Zero risco de chicken-and-egg:** o servidor do cliente pode vir 100% limpo (Ubuntu 24.04).
- **Idempotente e auditável:** cada passo é um script/runbook testado com verificação `PASS/FAIL` automática.
- **Segurança:** segredos de provisionamento nunca ficam gravados na máquina do cliente além do `.env` (`0600`) estritamente necessário.

### Ordem Exata de Provisionamento (Validada na nossa própria VPS)

| Ordem | Camada | Ações Automatizadas pelo Agente de Deploy | Gate de Verificação |
| :---: | :--- | :--- | :--- |
| **1** | **Base OS & Edge** | Hardening Ubuntu, UFW (80/443/22), Docker + Compose, Caddy (Auto-TLS Let's Encrypt), Swap e backup cron. | `docker ps` OK, TLS ativo |
| **2** | **Gateway IA** | Criar Virtual Key isolada no LiteLLM (`api.atlas-si.com/v1`) com teto de orçamento do cliente (ou configurar BYOK). | Teste de inferência `HTTP 200` |
| **3** | **AtlasDesk (1.º)** | 1) Criar/ligar Supabase Cloud (ou Postgres)<br>2) Ativar extensões exatas (`uuid-ossp`, `pgcrypto` em `extensions`; `vector`, `citext`, `pg_trgm`, `unaccent` em `public`)<br>3) Aplicar `baseline.sql` + migrations delta + `NOTIFY pgrst, 'reload schema'`<br>4) Gravar chave AES-256 `nuvemshop_oauth_key` em `private.app_secrets`<br>5) Subir `atlas-desk` + `redis` + `srh` com `.env` (`0600`)<br>6) Configurar SMTP Resend + Templates de e-mail (`&token_hash=`) + URL Configuration<br>7) Executar `bootstrap-owner` + `platform_branding` + Funis/Etapas do Blueprint<br>8) Emitir Token MCP/API com menor privilégio (`role:manager`, `actor:ai_agent`) | `251+` tabelas, `HTTP 200` em `/` e `/login`, zero erros `PGRST205`, `POST /api/mcp` `tools/list` = `200` |
| **4** | **AtlasBot (2.º)** | 1) Subir `AtlasBot` + edge proxy (se contratado)<br>2) Injetar Virtual Key IA sobre **HTTPS**<br>3) Gravar `.atlasdesk.env` (`0600`) com o token MCP<br>4) Criar bots e salas via API nativa (`/api/bots` e `/api/groups`)<br>5) Carregar playbooks e contratos do cliente | Bot responde no grupo e executa `crm_list_pipelines` via MCP com sucesso |
| **5** | **Handover & QA** | Gerar relatório `PASS/FAIL`, entregar acessos ao cliente, rotacionar/revogar chave SSH temporária (em `0C`), agendar revisão semanal. | Relatório assinado + Cliente logado |

---

## 5. Fase 3 — Plano de Validação Real (Dogfooding com a Equipa PSI)

Vamos validar **cada etapa deste blueprint** na prática usando a nossa própria infraestrutura (`desk.atlashub.si` + `bot.atlashub.si` + equipa **PSI**):

1. **Testar o fluxo ponta a ponta PSI → AtlasDesk (MCP):** criar/enriquecer oportunidades de teste no pipeline `psi-intelligence`, mover etapas (`Descoberta` → `Auditoria` → `Arquitetura` → `Protótipo` → `QA Aprovado`), anexar dossiês e validar auditoria no CRM.
2. **Medir custos reais:** acompanhar o consumo separado das Virtual Keys `AtlasBot-PSI-P1` e `AtlasDesk-SaaS` no LiteLLM para definir a tabela de preços comercial.
3. **Medir fricções e transformar em automação:** cada ajuste manual que fizemos hoje (`citext`, `private.app_secrets`, templates de e-mail com `&token_hash=`, `platform_branding`, token MCP) já está documentado acima para entrar no script único do futuro **Atlas Provisioner Agent**.
4. **Sprint Visual & i18n (pós-piloto):** aplicar 1 tema escolhido de `superdesign.dev` / `design-prompts` + ativar `EN` + gerar `FR` no fork `AtlasHub-Si/Atlas-Desk` e validar o fluxo de sync semanal com o upstream.
