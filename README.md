<div align="center">

# 4-Product One Community

**Experience before graduation. Proof before the diploma.**

An open-source, four-product career ecosystem connecting university students with real projects, real clients, and experienced professionals.

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Backend](https://img.shields.io/badge/backend-Django%20%2B%20DRF-092E20.svg)](FIRST/backend/README.md)
[![Frontend](https://img.shields.io/badge/frontend-Next.js%20%2B%20TypeScript-000000.svg)](FIRST/frontend/README.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](CONTRIBUTING.md)

[Problem](#the-problem) · [Products](#four-products-one-journey) · [Status](#project-status) · [Tech Stack](#tech-stack) · [Quick Start](#quick-start-first) · [Contribute](#contribute)

</div>

---

## The Problem

Much of traditional entry-level work — routine code, first drafts, basic analysis, simple design — can now be generated in minutes with AI tools. Employers still ask for "2+ years of experience," while the entry point where candidates actually earn that experience continues to narrow.

Across industries, the pattern is the same:

| Stakeholder | Gap |
|---|---|
| **New graduates** | Hold a degree without verifiable work history — rejected for lacking experience and unable to gain experience without being hired. |
| **Universities** | Provide strong theory while real systems, team workflows, and client delivery constraints sit outside the curriculum. |
| **Experienced professionals** | Want to pass on practical knowledge, but lack a structured channel that respects their time and effort. |
| **Companies** | Screen candidates based on resume claims instead of inspecting what candidates have actually built and delivered. |

## The Solution

**4-Product One Community** is a four-product ecosystem designed to bring students into real industry workflows before graduation:

1. **Students** build a verifiable track record on real projects, production-oriented systems, and collaborative teams.
2. **Experienced professionals** mentor students (paid or volunteer) and help shape the next generation in their discipline.
3. **Companies** evaluate early-career talent through delivered work and verified contributions rather than resume bullet points.
4. **Universities** strengthen their students' bridge to industry without altering existing curricula.

---

## Four Products, One Journey

```mermaid
flowchart LR
    A([Student]) --> F[FIRST<br/>Build together]
    F --> S[STEP<br/>Take paid work]
    S --> I[INTO<br/>Learn from mentors]
    I --> P[PATH<br/>Solve problems, get seen]
    P --> C([Companies<br/>review verified work])
    F -. portfolio .-> C
    S -. delivery history .-> C
    M([Experienced professional]) --> I
    M --> S
```

| Product | Purpose | Student Outcome | Status |
|---|---|---|---|
| **[FIRST](FIRST/README.md)**<br/>*Future Innovators Research & Source Team* | Project and open-source community: share projects, form teams, and contribute. | First real team experience and public contribution history. | **Implemented & deployed** |
| **[STEP](STEP/README.md)**<br/>*Student Talent Entry Platform* | Paid job marketplace for verified students with funded milestones, hourly tracking, and payout protection. | First client, first earnings, and first verified delivery review. | **Built; awaiting runtime & live payment verification** |
| **[INTO](INTO/README.md)**<br/>*Industry Navigation & Talent Orientation* | Paid and volunteer mentoring, including project mentoring and urgent unblocking sessions. | Industry guidance, faster debugging, and career direction. | **Scope defined** |
| **[PATH](PATH/README.md)**<br/>*Problem Arena for Talent & Hiring* | Hackathon/datathon-style competitions built around real company problems. | Proving skills on real problems and direct hiring visibility. | **Idea stage** |

### How the Products Reinforce Each Other

- **FIRST → STEP:** Contributors who build together in the community can win paid work from visible project contributions even without prior client history, and bid together as teams.
- **STEP → INTO:** Mentor reviews can be attached to STEP engagements when scope definition or deliverable review is needed.
- **INTO → FIRST:** Mentors discover student-led open projects and provide actionable feedback.
- **PATH → Ecosystem:** Company-sponsored problem arenas surface verified talent across all disciplines.
- **Shared Journey:** Completed projects, client deliveries, and contributions accumulate around one developer/student profile.

---

## Key Capabilities & Design Principles

- **Real work over simulations:** Real repositories, real teams, and real client deliverables.
- **Evidence-first evaluation:** Candidates are backed by committed contributions, snapshots, and completed deliveries rather than unverified claims.
- **Multi-disciplinary scope:** Starts with software engineering and extends across data/AI, design, video, translation, and content; mentoring is not restricted to software.
- **Security and consistency first:** Authentication, session management, payments, and private media access prioritize data integrity and fail-closed defaults.
- **Open-source transparency:** Code, architectural trade-offs, and product decisions are documented openly in the repository.

---

## Project Status

What is implemented versus what remains pending is tracked plainly:

| Area | Current State |
|---|---|
| **FIRST** | Implemented and deployed — accounts/sessions, Google & GitHub OAuth, GitHub App repository linking, project listings, applications/invitations, independent teams (`/ekipler`), public issue task discovery (`/gorevler`), private-repo file showcase, community feed, people discovery, direct messaging (`/mesajlar`), `.edu.tr` student email verification, and moderation (`/yonetim`). |
| **STEP** | Source implemented and source-reviewed across backend (Django/DRF), web UI (Next.js), and cross-platform desktop work-tracking client (PySide6 for Windows, macOS, and Linux X11). Runtime/build verification, live payment-provider checks, and signed OS packaging remain pending before production launch. |
| **INTO** | Product scope and mentoring flows defined in [INTO/README.md](INTO/README.md); implementation scheduled after STEP. |
| **PATH** | Initial concept documented in [PATH/README.md](PATH/README.md); competition format, evaluation metrics, and reward structure remain open. |

Detailed tracking documents (currently written in Turkish): [FIRST decisions](FIRST/kararlar.md), [STEP implementation status](STEP/uygulama-durumu.md), and [platform product notes](platform-urun-fikirleri.md).

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.13, Django 5.2, Django REST Framework, Gunicorn |
| **Data & Cache** | PostgreSQL (16 in FIRST, 18.6 in STEP compose), Redis 7 (FIRST sessions & rate limits) |
| **Frontend** | TypeScript, React 19, Next.js 16 |
| **Desktop Tracker (STEP)** | Python 3.13, PySide6, `mss`, `pynput`, `cryptography`, `keyring` (Windows / macOS / Linux X11) |
| **Infrastructure** | Docker Compose, nginx, Vercel (frontend) |
| **Auth & Integrations** | Google & GitHub OAuth (`django-allauth`), GitHub App selected-repository access |
| **Payments (STEP)** | Provider-abstracted milestone/hourly funding and payouts (simulator, `iyzico_sandbox`, `iyzico_live`) |

Architectural rationale is documented in [FIRST technical decisions](FIRST/teknik-kararlar.md) and [STEP technical decisions](STEP/teknik-kararlar.md).

---

## Project Structure

```text
.
├── FIRST/                        Project & open-source community
│   ├── backend/                  Django + DRF API, Docker Compose, tests
│   ├── frontend/                 Next.js + TypeScript web application
│   ├── contracts/                API and GitHub integration contracts
│   └── ...                       Product & technical decision records
├── STEP/                         Student paid-work marketplace
│   ├── backend/                  Independent Django + DRF API & ledger
│   ├── frontend/                 Next.js web application
│   ├── desktop/                  PySide6 native work-tracking client
│   ├── contracts/                API, domain, desktop, and provider contracts
│   └── deploy/                   Nginx & production compose configuration
├── INTO/                         Mentoring platform scope
├── PATH/                         Competition arena concept notes
├── docs/pitch/                   Grant and investor slide deck sources
├── .orchestrator/                Multi-product orchestration & verification CLI
├── AGENTS.md                     Development workflow protocol
└── platform-urun-fikirleri.md    Unified product notes across all four products
```

---

## Quick Start (FIRST)

> See [FIRST/backend/README.md](FIRST/backend/README.md) and [FIRST/frontend/README.md](FIRST/frontend/README.md) for full configuration, environment variables, and security notes. For STEP setup, see [STEP/README.md](STEP/README.md), [STEP/backend/README.md](STEP/backend/README.md), and [STEP/desktop/README.md](STEP/desktop/README.md).

```sh
git clone https://github.com/caglarkc/4-product-one-community.git
cd 4-product-one-community

# 1. Backend: copy the example env file and fill in your own secrets/values
cp FIRST/backend/.env.example FIRST/backend/.env
cd FIRST/backend
docker compose --env-file .env up -d --wait db redis
docker compose --env-file .env run --rm --no-deps backend python manage.py migrate --noinput
docker compose --env-file .env up -d --wait backend

# 2. Frontend
cd ../frontend
cp .env.example .env.local
npm install
npm run dev
```

To run the repository orchestration system verification from the root directory:

```sh
node .orchestrator/bin/orchestrator.mjs verify-system
```

---

## Open Source & Transparency

- **License:** [Apache License 2.0](LICENSE) — permissive open-source license with an explicit patent grant.
- **Decision records:** Product and technical decisions are stored alongside implementation status so decided vs. verified behavior stays distinct.
- **Secret management:** Credentials and API keys are never committed; only `.env.example` templates are tracked. See [SECURITY.md](SECURITY.md).
- **Community standards:** All contributors are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Contribute

This project practices what it aims to build — real experience on a real codebase:

- **Students:** Start with well-scoped issues across documentation, tests, UI polish, or bug fixes.
- **Engineers:** Review system architecture, contracts, security boundaries, and performance.
- **Industry professionals:** Share feedback on mentoring models, verification workflows, and hiring signals.
- **Organizations:** Reach out via [@caglarkc](https://github.com/caglarkc) for university pilots, problem sponsorship, or grant partnerships.

See [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## License

Released under the [Apache License 2.0](LICENSE). Copyright © 2026 Ali Çağlar Koçer and contributors.
