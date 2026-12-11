<div align="center">

# Moisés Costa
### Senior Python & AI Backend Engineer

Rio de Janeiro, Brazil 🇧🇷 · Remote Worldwide 🌐  
*Building resilient backend microservices, high-throughput APIs, and production Generative AI systems.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Moisés_Costa-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/moises-costa-rj/)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Finish--him-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/Finish-him)
[![Email](https://img.shields.io/badge/Email-moises.costa12345%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:moises.costa12345@gmail.com)

```text
12+ Years in IT • 6+ Years with Python • 3+ Years Production GenAI / Agents
FastAPI • PostgreSQL • pgvector • Docker • GCP • RAG • MCP • LangGraph
```

---

</div>

## 🔭 Core Technical Stack

```text
Backend:      Python (3.10–3.13) · FastAPI · Pydantic v2 · SQLAlchemy · Elysia / Bun · REST APIs · Asyncio
AI & Agents:  OpenAI API · Anthropic Claude · Tool Calling · MCP · LangGraph · Hybrid RAG · Local LLMs
Databases:    PostgreSQL 16 · pgvector · Redis · SQLite · Supabase · Schema Modeling & Migrations
Infra & Ops:  Docker · Linux (Debian/Ubuntu) · GCP (GCE, Cloud Run, Secret Manager, IAP) · Traefik v3 · CI/CD
Quality:      Pytest · Ruff · Mypy · Clean Architecture · Observability & Structured Logging
```

---

## 🏛️ Featured Engineering Case Studies

### 🔍 [Atlas — Semantic Search](https://cendarlab.com/work/atlas)
Semantic search for institutional asset information, built to help teams navigate complex records. Internal project: institutional records and source code are not published.

### 📄 [Logos — Document Extraction](https://cendarlab.com/work/logos)
Structured extraction that turns complex documents into validated, usable data: structured JSON checked against Pydantic data contracts before it goes downstream. Internal project; examples discussed in interviews use synthetic data.

### ⚡ [AI Gateway — LLM Infrastructure](https://cendarlab.com/work/gateway)
A common entry point for model calls, with attention to validation, observability and cost. Internal engineering work.

### ⚖️ [Artemis — Constitutional-Law Tutor](https://cendarlab.com/work/artemis)
An AI tutor for the second phase of Brazil's OAB bar exam, focused on legal reasoning and written answers.

### 📐 [Arquimedes — Mathematics Study Assistant](https://cendarlab.com/work/arquimedes)
A RAG-based mathematics tutor and study assistant for structured learning workflows.

*No unverified latency, savings or accuracy claims are used in this portfolio.*

---

## 🏗️ High-Level System Architecture

```text
 ┌──────────────────────┐         ┌──────────────────────┐
 │   External Clients   │         │  Webhooks / Gateway  │
 │ (React/Next.js/Apps) │         │ (WhatsApp/Messaging) │
 └──────────┬───────────┘         └──────────┬───────────┘
            │                                │
            ▼                                ▼
 ┌────────────────────────────────────────────────────────┐
 │            Traefik v3 Cloud Edge (TLS/SSL)             │
 └──────────────────────────┬─────────────────────────────┘
                            │
            ┌───────────────┴───────────────┐
            ▼                               ▼
 ┌─────────────────────┐         ┌─────────────────────┐
 │  FastAPI Services   │         │ Bun/Elysia Gateway  │
 │  (Core Domain Logic)│         │ (High-Throughput In)│
 └──────────┬──────────┘         └──────────┬──────────┘
            │                               │
            ├───────────────┬───────────────┘
            ▼               ▼
 ┌────────────────────┐  ┌─────────────────────────────────┐
 │   PostgreSQL 16    │  │     Autonomous Agent Engine     │
 │  (pgvector / Rel.) │  │ (Tool Calling, MCP, Hybrid RAG) │
 └────────────────────┘  └────────────────┬────────────────┘
                                          │
                                          ▼
                         ┌─────────────────────────────────┐
                         │ LLMs: OpenAI / Claude / Local   │
                         └─────────────────────────────────┘
```

---

## 💬 Get In Touch

- **Email:** [moises.costa12345@gmail.com](mailto:moises.costa12345@gmail.com)
- **LinkedIn:** [linkedin.com/in/moises-costa-rj](https://www.linkedin.com/in/moises-costa-rj/)
- **Time Zone:** Rio de Janeiro, Brazil (UTC-3) — *Smooth business hours overlap with US (EST/PST) and European (CET) teams.*

<details>
<summary>Histórico de governança da conta Finish-Him</summary>

Na consolidação registrada no antigo repositório `.github`, `Finish-Him` guardava o perfil público e o histórico de governança; `finish-him-monorepo` reunia projetos, ferramentas, estudos e dados privados; e `workspace-meta` documentava o workspace local.

Os históricos dos repositórios anteriores foram incorporados ao monorepo. Antes da remoção dos repositórios de origem, as branches legadas relevantes foram preservadas como tags `legacy/...`. A consolidação não abrangia os produtos da [Msc-Company-Org](https://github.com/Msc-Company-Org) nem os projetos institucionais do [Detran-RJ](https://github.com/Detran-RJ).

</details>
