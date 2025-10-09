# Run Planner - Application Development
This wiki gives a crisp, repeatable workflow for contributing using WSL2, Docker Compose, and GitHub.

## Workflows:
Product
- [Product Description](Product-Description)
- [Themes & User Stories](Themes-and-User-Stories)
- [Feature Registry](Feature-Registry)

Development
- [Developer Workflow](Developer-Workflow)
- [Local Testing (WSL)](Local-Testing)
- [Branching & PRs](Branching-and-Pull-Requests)
- [CI/CD Pipeline](CI-CD)

Visuals
- [How We Ship](How-We-Ship)

Useful Resources
- [[Daily Checklist]]
- [[Appendix: Useful Commands]]
- [[Glossary]]

Standards & Governance: 

- [[PR Template — Feature]]
- [[PR Template — Bugfix]]
- [[Issue Template — Feature Request]]
- [[Issue Template — Bug Report]]
- [[Issue Templates — config.yml]]
- [[CODEOWNERS]]
- [[Branch Protection]]
- [[Review Rota & Auto‑Assign]]

## Branch/CI model (tl;dr):

* `main` is protected and always deployable.
* Work happens on short‑lived branches: `feat/…`, `fix/…`, `chore/…`.
* PRs are draft until CI passes. Squash‑merge into main.