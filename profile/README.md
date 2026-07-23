<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img src="./assets/header-dark.svg" alt="Forjelo — Deep technology, applied intelligence" width="100%">
</picture>

<br/>

**Forjelo is an engineering institution for deep technology and applied intelligence.**

We design, build, and operate software, cloud, and machine-learning systems  
for enterprise and the public sector — with the rigor those domains demand.

<br/>

<a href="https://forjelo.com/">
  <img src="https://img.shields.io/badge/Website-forjelo.com-F5620F?style=for-the-badge&logoColor=white" alt="Website">
</a>
<a href="https://forjelo.com/labs">
  <img src="https://img.shields.io/badge/Labs-The_systems_we_run-18181B?style=for-the-badge&logoColor=white" alt="Labs">
</a>
<a href="https://discord.gg/paVk4FpsR">
  <img src="https://img.shields.io/badge/Discord-Join_us-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
</a>
<a href="https://huggingface.co/forjelo">
  <img src="https://img.shields.io/badge/🤗_Hugging_Face-forjelo-FFD21E?style=for-the-badge&logoColor=black" alt="Hugging Face">
</a>

<br/><br/>

`Bespoke at scale` · `Auditable by design` · `Engineered, not assembled`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>

</div>

## ⬢ Scale and personalization stopped being a trade-off

Most software forces a choice. A studio tailors every build but can't scale it; a product scales but bends you to fit it. Forjelo is a Deep Tech engineering institution built to refuse that choice — to deliver the depth of bespoke work at the reach of a product.

That refusal has a cost: it can't run on off-the-shelf parts. It runs on technology we engineer ourselves — the systems below. They don't standardize your solution. They're the leverage that lets us go further into it, faster, without cutting corners on what makes it yours.

> **The machinery exists so the work can stay bespoke — not so it can stop being.**

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

## ⬢ One chain, engineered end to end

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/chain-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/chain-light.svg">
  <img src="./assets/chain-dark.svg" alt="The four fronts: Infrastructure &amp; Cloud, Machine Learning &amp; AI, Software Development, Corporate Academy" width="100%">
</picture>
</div>

<table>
<tr>
<td width="50%" valign="top">

**`01` Infrastructure & Cloud**  
The ground software runs on — provisioned, hardened, and shaped to the build, not rented as a one-size default.

</td>
<td width="50%" valign="top">

**`02` Machine Learning & AI**  
Applied intelligence engineered into the product itself, where it earns its place — not bolted on as a feature.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**`03` Software Development**  
Custom systems built to fit the problem exactly, then made to scale — the core of what Forjelo delivers.

</td>
<td width="50%" valign="top">

**`04` Corporate Academy**  
Capability transferred to the teams who own the software next, so the work outlasts the engagement.

</td>
</tr>
</table>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

## ⬢ The Labs — the systems we build and run

<div align="center"><sub><i>Proprietary technology, in the open · <a href="https://forjelo.com/labs">forjelo.com/labs</a></i></sub></div>

<br/>

### `01 · Infrastructure` — Stithy
**Your server, under control — without the complexity.**

A complete admin panel with layered security — Cloudflare Access, custom auth, and TOTP — guarding every action. From the dashboard to a WebSocket-powered Web Terminal, through full Docker container management (streamed logs, start/stop/restart/remove), to a deploy module that takes a `.zip`, parses the `.env` to separate configs from secrets, and pushes everything as Docker Secrets automatically. Image registry, stack management, all wrapped in a clean, deeply responsive UI — because controlling a server from your phone should be simple too.

<br/>

### `02 · Infrastructure` — Forje Cloud
**DevOps from hostname to HTTPS — without opening a single port.**

`pip install forje-cloud` turns a clean Debian or Ubuntu box into a production-ready edge: hostname, deploy user, Docker in Swarm mode, Traefik routing by label, a Cloudflare tunnel with wildcard DNS and automatic TLS — all with every inbound port closed, traffic arriving through a single outbound connection. Every step asks *"does this already exist, and is it correct?"* before touching anything: what's already right is left alone, what diverges is reported as drift and the run stops there, and an `exit 0` is never taken on faith. Volumes, databases, and images back up automatically to Cloudflare R2; logs are classified, and anything serious arrives explained by AI on Telegram; every run documents itself in an `INFRASTRUCTURE.md`, logged to a tamper-evident audit trail.

[![PyPI](https://img.shields.io/badge/PyPI-forje--cloud-F5620F?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/forje-cloud/)

<br/>

### `03 · Web development` — Fabbro
**Security and structure, done once — imported everywhere.**

A Python web framework built to accelerate production Web systems — backend and traditional frontend alike — around a fixed contract and an opinionated design. `pip install fabbro` scaffolds a project on top of a reusable `core/`: authentication with Argon2id and session rotation, CSRF and CSP on every mutation, rate-limiting policy by IP and user, an encrypted secret vault, a SQL db-backed background worker queue with atomic claim and crash recovery, and an API registry for binding external integrations as stable, callable aliases. Nothing security- or config-relevant is hardcoded into logic: cookie flags, token TTLs, rate limits, and role policy live in versioned YAML. Fabbro ships discipline as infrastructure — a contract the architecture holds, not one a developer has to remember.

[![PyPI](https://img.shields.io/badge/PyPI-fabbro-F5620F?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/fabbro/)

<br/>

### `04 · Web Development` — Forje Studio
**A design system that ships pixels — not just tokens.**

A design-and-motion studio that runs entirely as `index.html`, opened with two clicks — no build step, no server, no image AI. A persistent brandbook drives deterministic templates and a scene compositor across two modes: **Design**, carousel slides combining template × format × per-slide image and mask, with 8 page-indicator styles and full manual editing; and **Motion**, a scene timeline with 15+ entrance and exit transitions per scene, played live on stage exactly as it renders to video. Composition draws from 90+ components — cards, KPIs, real SVG charts, terminals, QR codes and Code 128 barcodes generated from scratch, ~44 geometric shapes, and 8 procedurally generated backgrounds. Everything exports full-bleed and deterministic: PNG, JPG, a standalone HTML player, WebM or true frame-exact MP4 via WebCodecs, and a hand-written, zero-dependency PDF and OOXML PPTX writer.

[![Live](https://img.shields.io/badge/Live-studio.forjelo.com-F5620F?style=flat-square&logoColor=white)](https://studio.forjelo.com/)

<br/>

### `05 · Full Stack` — Forjelo Platform
**One platform. Every system a business actually runs on.**

The operating system behind running Forjelo itself: one system of record instead of a dozen disconnected tools. Project management and a professional CRM sit alongside full AI agent management — an LLM API registry, versioned system prompts controlled through the UI, RAG backed by FAISS and sentence-transformers, and per-agent dedicated memory, all with full telemetry, so agents are infrastructure the business runs on rather than scripts running beside it. Marketing runs end to end: a complete blog and content pipeline, proprietary tracking with dedicated lead-intake endpoints, and pixel and link tracking built in-house rather than rented. A BI layer reads across all of it.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

## ⬢ Four disciplines, one standard

Full-stack engineering across the surfaces that matter — each delivered with dedicated consulting and ongoing operation.

<table>
<tr>
<td valign="top" width="25%">

**Software Development**  
Opinionated Python stacks (Flask, FastAPI, Postgres, Redis, RQ); other stacks by specific agreement.

</td>
<td valign="top" width="25%">

**Cloud Infrastructure**  
Private, on-premise, or multi-cloud, planned and implemented end to end.

</td>
<td valign="top" width="25%">

**AI & Machine Learning**  
Data pipelines, model training, RAG, and managed inference.

</td>
<td valign="top" width="25%">

**Corporate Academy**  
A complete corporate university, stood up inside your organization.

</td>
</tr>
</table>

<br/>

### High-performance compute, operated

Our standard infrastructure runs high-performance compute engines across **nine regions**, on a hardened stack — Ubuntu, Cloudflare, Docker, and Traefik — provisioned and kept running by us. Kubernetes, multi-cloud, and custom on-premise architectures are available by specific agreement.

<div align="center">

`US West` · `US Central` · `US East` · `United Kingdom` · `EU` · `India` · `Singapore` · `Japan` · `Australia`

</div>

<br/>

### From raw data to live inference

We run the full lifecycle — and each stage stands on its own, taken up wherever you need us.

- **Data pipelines** — extraction, synthetic or proprietary data, centralized, sanitized, and normalized into a model-ready dataset.
- **Training** — local LLMs and SLMs, from scratch or fine-tuned; agile SLMs for classification, embeddings, summarization, and more.
- **RAG** — retrieval with FAISS and Sentence Transformers.
- **Managed inference** — a complete API with secure key issuance and management.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

## ⬢ Depth you can audit

Serious systems aren't bought off a shelf — they're engineered, operated, and answered for. Every Forjelo engagement runs on systematized, auditable processes: traceable, logged, and governed by an active compliance and corporate-governance program. We prove ourselves by capability and method, not by slogans.

<table>
<tr>
<td align="center" width="33%">

### `R&D`
**Hardware & ML research**  
<sub>Scientific research in enterprise compute hardware, bare-metal servers, and machine learning.</sub>

</td>
<td align="center" width="33%">

### `Own.`
**Proprietary agent framework**  
<sub>Built for cost reduction, with measured savings of an order of magnitude versus comparable frameworks.</sub>

</td>
<td align="center" width="33%">

### `360°`
**Process-driven delivery**  
<sub>Systematized, traceable, and logged, with living operational playbooks and agile.</sub>

</td>
</tr>
</table>

<sub>**Compliance & governance** — an active program with corporate governance and risk management; prospectus available on request.</sub>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

## ⬢ Technology

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/Docker_Swarm-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Swarm">
<img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik">
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare">
<img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white" alt="FAISS">
<img src="https://img.shields.io/badge/🤗_Transformers-FFD21E?style=flat-square&logoColor=black" alt="Sentence Transformers">
</p>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/divider-light.svg">
  <img src="./assets/divider-dark.svg" alt="" width="100%">
</picture>
</div>

<div align="center">

## ⬢ These are ours. The next one is built around you.

Everything in the Labs was engineered to deliver work that stays bespoke at scale.  
That same machinery goes into what we build for you — shaped around what you're making,  
not a template you fit into.

**Bring us the project; we'll show you how Forjelo would build it.**

<br/>

<a href="https://forjelo.com/">
  <img src="https://img.shields.io/badge/Start_a_conversation-forjelo.com-F5620F?style=for-the-badge&logoColor=white" alt="Website">
</a>
<a href="https://discord.gg/paVk4FpsR">
  <img src="https://img.shields.io/badge/Discord-Talk_to_us-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
</a>
<a href="https://forjelo.com/blog">
  <img src="https://img.shields.io/badge/Blog-18181B?style=for-the-badge&logoColor=white" alt="Blog">
</a>

<br/>

<a href="https://huggingface.co/forjelo"><img src="https://img.shields.io/badge/🤗-Hugging_Face-FFD21E?style=flat-square&logoColor=black" alt="Hugging Face"></a>
<a href="https://x.com/joinforjelo"><img src="https://img.shields.io/badge/X-@joinforjelo-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
<a href="https://www.instagram.com/joinforjelo/"><img src="https://img.shields.io/badge/Instagram-@joinforjelo-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram"></a>
<a href="https://www.youtube.com/@Forjelo"><img src="https://img.shields.io/badge/YouTube-@Forjelo-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
  <img src="./assets/footer-dark.svg" alt="" width="100%">
</picture>

</div>
