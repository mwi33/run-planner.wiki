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

[[How We Ship]] — visual overview of the workflow

[[Onboarding (WSL)]] — first‑time setup

[[Local Testing (WSL Box)]] — run, test, and migrate locally

[[Branching & Naming]] — house style

[[Feature Workflow]] — create branch → push → PR → merge

[[Review & Merge]] — reviewer & author playbooks

[[WSL Do’s & Don’ts]] — speed & reliability

[[Daily Checklist]] — minimal steps that keep things tidy

[[Appendix: Useful Commands]] and [[Glossary]]

Standards & Governance: 

[[PR Template — Feature]] • [[PR Template — Bugfix]] • [[CODEOWNERS]] • [[Branch Protection]]

## Branch/CI model (tl;dr):

* `main` is protected and always deployable.
* Work happens on short‑lived branches: `feat/…`, `fix/…`, `chore/…`.
* PRs are draft until CI passes. Squash‑merge into main.