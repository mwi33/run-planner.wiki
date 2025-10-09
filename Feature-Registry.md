# 📘 Feature Registry

## This content is draft with placeholder information.  No features have been started

A live index mapping product themes to implementation status.  
Each row links to the GitHub Issue and Pull Request where work occurs.

| Theme | Feature | Status | Issue | PR | Notes |
|-------|----------|--------|-------|----|-------|
| Planning & Session Setup | Run creation wizard | 🧱 In Dev | [#24](../../issues/24) | [#56](../../pull/56) | Baseline UI built |
| Setup Provenance | Setup manifest hashing | ✅ Released | [#33](../../issues/33) | [#71](../../pull/71) | Linked to storage API |
| Telemetry Integration | MoTeC CSV import | 🚧 Testing | [#42](../../issues/42) | [#82](../../pull/82) | Needs error handling |
| Comparative Analysis | Delta dashboard | 🔜 Planned | — | — | Awaiting design review |

**Status keys:**  
✅ Released 🧱 In Development 🚧 Testing 🔜 Planned 🌀 Backlog  

---

### How to Update
1. When a new feature issue is created, add a row under its theme.  
2. Update the status as work progresses through the CI/CD pipeline.  
3. On merge to main, mark as ✅ Released and link the PR.  

---

### Cross-References
- [Themes & User Stories](Themes-and-User-Stories)  
- [CI/CD Pipeline](CI-CD)