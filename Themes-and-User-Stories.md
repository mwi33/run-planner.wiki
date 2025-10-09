# 🧩 Product Themes and User Stories

This document translates our product vision into actionable work.  
Each theme represents a major functional area of Run Planner and links directly to GitHub issues.

---

## Theme 1 — Planning & Session Setup
**Goal:** Structured, repeatable creation of run plans.

**User Stories**
- As a driver, I want to create a new run plan with session details so I can organise testing.
- As an engineer, I want to specify tyres, fuel, and weather for consistent comparisons.
- As a user, I want to duplicate a prior plan to build new baselines.

**Feature Candidates**
- Create a Run Plan based on my objectives for the particular session
- Run-creation wizard with templates  
- Objective tagging and filtering  
- Plan cloning/versioning  

---

## Theme 2 — Setup Provenance & Version Control
**Goal:** Maintain verifiable lineage of every setup.

**User Stories**
- As an engineer, I want to upload or link setup files so each test has a traceable configuration.
- As a developer, I want to generate hash IDs for setups to ensure integrity.
- As a user, I want to compare setup parameters between runs.

**Feature Candidates**
- Setup manifest (Merkle-tree) generator  
- Side-by-side setup comparison  
- Git-linked version references  

---

## Theme 3 — Telemetry Integration
**Goal:** Correlate telemetry with setup and session data.

**User Stories**
- As a driver, I want to link telemetry files to runs for performance analysis.
- As an analyst, I want auto-detected lap metrics for quick summaries.
- As a developer, I want an API-friendly telemetry import layer.

**Feature Candidates**
- File upload / URL linking  
- Parsers for MoTeC, CSV, JSON  
- Auto-generated summary metrics  

---

## Theme 4 — Qualitative Feedback & Context
**Goal:** Combine driver feel with quantitative data.

**User Stories**
- As a driver, I want to log subjective feedback for each stint.
- As an engineer, I want to tag recurring handling notes.

**Feature Candidates**
- Rich-text / Markdown notes  
- Feedback tagging system  
- Optional AI summary tools  

---

## Theme 5 — Comparative Analysis & Reporting
**Goal:** Quantify the impact of changes between runs.

**User Stories**
- As a driver, I want to compare runs side-by-side.
- As a user, I want automated reports highlighting key deltas.

**Feature Candidates**
- Comparison dashboard  
- Report generator (Markdown → PDF)  
- Graphs and statistical visualisations  

---

## Theme 6 — Collaboration & Workflow Integration
**Goal:** Enable multi-user coordination and CI/CD alignment.

**User Stories**
- As a team, I want shared access to plans and data.
- As a developer, I want run status tracking (planned / in progress / complete).

**Feature Candidates**
- Authenticated team workspaces  
- Role-based permissions  
- GitHub integration hooks  

---

## Theme 7 — System Foundations & Architecture
**Goal:** Ensure a stable, testable, secure system base.

**User Stories**
- As a developer, I want Dockerised local dev for consistency.
- As a DevOps engineer, I want automated tests and environment validation.

**Feature Candidates**
- Flask + SQLAlchemy backend with Alembic migrations  
- Docker Compose environment  
- GitHub Actions CI/CD workflows  

---

### Related Links
- [Feature Registry](Feature-Registry)  
- [Developer Workflow](Developer-Workflow)