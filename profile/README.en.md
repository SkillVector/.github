<div align="center">

<img src="https://raw.githubusercontent.com/SkillVector/.github/main/profile/assets/icon.png" alt="SkillVector app icon" width="128" height="128">

# SkillVector · 智向

**Align Your Skill Vector. Navigate Your Career Path.**

Full-cycle AI career navigation, bidirectional skill-vector matching, deterministic resume typesetting, and real-time voice/video mock interview platform for university AI programs.

[Frontend `web`](https://github.com/SkillVector/web) · [Backend `server`](https://github.com/SkillVector/server) · [简体中文](https://github.com/SkillVector/.github/blob/main/profile/README.md)

</div>

---

### Overview

**SkillVector** bridges the gap between university AI curricula and industry talent demands. Designed for desktop and mobile browsers alike, it connects **early-year career discovery, AI-calibrated skill assessment, 1–1.5 page A4 resume generation, multi-round voice/video mock interviews, batch enterprise talent recommendation, and curriculum analytics** in one unified platform.

### Core Modules

| Module | Engineering Highlights |
| :--- | :--- |
| **JD Intelligence & Career Atlas** | Structured LLM extraction of skill requirements, availability windows, and career trajectories from enterprise job descriptions contributed by faculty, students, and alumni. |
| **Calibrated Skill Profiling** | Combines student self-evaluation with dynamic AI-generated verification quizzes to build objective skill vectors, radar gap charts, and semester-by-semester learning roadmaps. |
| **Deterministic A4 Resume Studio** | Powered by structured JSON + **Typst** native typesetting in Rust, rendering clean 1–1.5 page A4 PDFs in milliseconds with live editing and job-targeted tailoring. |
| **Voice & Video Mock Interviewer** | Full-duplex WebSocket phone & video interview modes with stateful multi-round progression (Technical Round 1 → Project Deep-Dive Round 2 → Behavioral/HR) and weakness diagnostics. |
| **Faculty Matching & Analytics** | Matches students by skill vector and internship schedule, batch-exports tailored resumes as `.zip`, and aggregates cohort skill gaps to guide curriculum iteration. |

### Repositories

| Repository | Scope | Stack |
| :--- | :--- | :--- |
| [**SkillVector/web**](https://github.com/SkillVector/web) | Responsive Desktop & Mobile H5 frontend, live resume editor, real-time voice/video interview terminal, ECharts analytics | `React` · `TypeScript` · `Vite` · `Tailwind CSS` · `shadcn/ui` · `ECharts` |
| [**SkillVector/server**](https://github.com/SkillVector/server) | High-concurrency API server, full-duplex WebSocket interview state machine, skill-vector matching engine, Typst PDF renderer | `Rust` · `Axum` · `Tokio` · `SQLx` · `PostgreSQL` · `Typst` |

---

<div align="center">

**SkillVector · Rust × React · Full-Cycle AI Career Intelligence**

</div>
