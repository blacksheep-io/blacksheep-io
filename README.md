<!--
  PROFILE: blacksheep-io — THE PRIVATE ENGINEERING LAB
  Palette: graphite #101214 · charcoal #191D20 · ivory #E6E3DA · steel #929A9E · terminal green #8BAF91 · amber #C49A60
  Rules: no badge walls, no streak widgets, no fabricated stats. Every claim below is evidenced in a linked repository.
-->

![Private Engineering Lab](assets/banner.svg)

```text
$ whoami
CSTE undergraduate — Noakhali Science and Technology University (NSTU), Bangladesh.
I build intelligent systems, then I try to understand — and document — exactly why they work.
```

## 01 — About

| | |
|---|---|
| **Study** | Computer Science & Telecommunication Engineering (CSTE), undergraduate |
| **Build** | Retrieval systems, fraud-investigation tooling, autonomous-planning research, full-stack platforms |
| **Research** | Explainable AI · multilingual information retrieval · uncertainty-aware planning under distribution shift |
| **Currently learning** | IT infrastructure & networking in depth (CCNA track, Linux administration) — hands-on, not certificate-first |
| **Approach** | Build first. Measure honestly. Publish the negative results too. |

Problems that hold my attention: systems that must *explain* their decisions, models that fail
silently when the world changes, and infrastructure that has to stay trustworthy under load.

## 02 — Technical Arsenal

*Only technologies evidenced in the repositories below. Nothing aspirational is listed.*

| Domain | Stack |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · SQL · HTML/CSS · PowerShell / Batch |
| **AI / ML** | PyTorch · ONNX Runtime · multilingual E5 embeddings · TF-IDF / BM25 hybrid retrieval · faster-whisper · LLM APIs (OpenAI / Gemini / Anthropic) · NumPy |
| **Backend** | FastAPI · Node.js · Streamlit · Cloudflare Workers · REST API design |
| **Frontend** | React · Vite · Tailwind CSS · WebGL / Three.js-style procedural graphics |
| **Data** | PostgreSQL · SQLite · Cloudflare D1 · Redis · SQLAlchemy (async) · Alembic |
| **Tools & Infra** | Git / GitHub · Docker Compose · Vercel · Supabase · pytest / unittest |

## 03 — Featured Engineering Projects

| Project | Problem → Approach | Stack | Status |
|---|---|---|---|
| **[SHERLOCKED](https://github.com/blacksheep-io/SHERLOCKED)** | Investigators drown in multilingual case reports → local, explainable retrieval lab combining TF-IDF, BM25, multilingual E5 embeddings and hybrid ranking, with source-grounded explanations over fictional Bangla/English corpora | Python · PyTorch · Streamlit · SQLite | Active research application |
| **[LATENTDRIVE](https://github.com/blacksheep-io/LATENTDRIVE)** | World-model planners fail under distribution shift → independent research platform around Autoware's LatentDrive (V-JEPA): own simulator, baselines, safety monitor, OOD / calibration modules. Real ONNX model verified by SHA-256 and run; negative results documented | Python · ONNX Runtime · NumPy | Research platform — P1/P2 complete, real-data evaluation next |
| **[FRAUDNET-X](https://github.com/blacksheep-io/FRAUDNET-X)** | Fraud alerts without evidence are unusable → local investigation workbench: explainable scoring (logistic regression / naive Bayes / soft vote), account graphs, case review and audit trail on synthetic data, honestly scoped | TypeScript · Python · SQLite | Working milestone; external benchmarks are future work |
| **[EcoCircuit](https://github.com/blacksheep-io/Ecocircuit)** | E-waste disappears into informal channels → lifecycle platform: device submissions, collection assignment, processing records with mass-balance validation, role-based dashboards. [Live](https://ecocircuit-amber.vercel.app) | TypeScript · React · Cloudflare Workers · D1 | Live — university Software Engineering project |
| **[VidBrief](https://github.com/blacksheep-io/vidbrief)** | Hours of video, minutes of value → async pipeline (yt-dlp → faster-whisper → chunked LLM synthesis) producing structured, typeset reading documents with Bengali support. [Live](https://vidbrief-ten.vercel.app) | Python · FastAPI · React · Redis · PostgreSQL | Complete — 30/30 backend tests passing |
| **[Hawkline](https://github.com/blacksheep-io/hawkline)** | Computer Graphics, taken seriously → original retro 3D aerial combat game: WebGL, procedural graphics, arcade flight physics, AI opponents, 8v8 room multiplayer | TypeScript · WebGL · Node.js · WebSockets | Complete academic project |

## 04 — Current Research & Exploration

```text
[ ] Explainable AI            — retrieval and scoring systems that show their evidence
[ ] Multilingual IR           — Bangla / English / mixed-language search that actually works
[ ] Autonomous mobility       — uncertainty, OOD detection and calibration for planners
[ ] Networks & security       — fraud graphs, forensic tooling, infrastructure fundamentals
[ ] AI agents & automation    — MCP-based developer tooling, used critically, not decoratively
```

## 05 — Engineering Principles

- **Evidence over impression.** If a number is on this page, it was measured in a linked repo.
- **Negative results are results.** LATENTDRIVE documents where its safety layer fails, and why.
- **Reproducibility first.** Pinned dependencies, lockfiles, setup scripts, dated test results.
- **No theatre.** No fake benchmarks, no borrowed publications, no inflated titles.

## 06 — Connect

| | |
|---|---|
| **University mail** | rashedul0117@student.nstu.edu.bd |
| **GitHub** | [github.com/blacksheep-io](https://github.com/blacksheep-io) |

<sub>Profile last audited: December 2026 · Palette and layout: "The Private Engineering Lab"</sub>
