# Run‑Planner — Contributor Guide

Welcome. This wiki gives a crisp, repeatable workflow for contributing using WSL2, Docker Compose, and GitHub.

## Steps:

[[How We Ship]] — visual overview of the workflow

[[Onboarding (WSL)]] — first‑time setup

[[Local Testing (WSL Box)]] — run, test, and migrate locally

[[Branching & Naming]] — house style

[[Feature Workflow]] — create branch → push → PR → merge

[[Review & Merge]] — reviewer & author playbooks

[[WSL Do’s & Dont's]] — speed & reliability

[[Daily Checklist]] — minimal steps that keep things tidy

[[Appendix: Useful Commands]] and [[Glossary]]

## Branch/CI model (tl;dr):

`main` is protected and always deployable.

Work happens on short‑lived branches: `feat/…`, `fix/…`, `chore/…`.

PRs are draft until CI passes. Squash‑merge into `main`.