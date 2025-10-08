# Onboarding (WSL)
## Prerequisites

Windows 10/11 with WSL2 + Ubuntu

Docker Desktop with WSL integration (for Ubuntu)

VS Code + extensions: Remote‑WSL, Dev Containers, Python, Docker, GitHub PRs & Issues

GitHub access (collaborator or fork); GitHub CLI (`gh`) optional

## One‑time WSL setup
~~~bash
# open Ubuntu (WSL)
sudo apt update && sudo apt install -y git build-essential python3-venv

# git identity
git config --global user.name "Your Name"
git config --global user.email "your@email"

# SSH for GitHub
ssh-keygen -t ed25519 -C "your@email"
cat ~/.ssh/id_ed25519.pub # add to GitHub > Settings > SSH and GPG keys
~~~
## Clone the repo (Linux FS, not /mnt/c)
~~~bash
mkdir -p ~/code && cd ~/code
git clone git@github.com:<org-or-user>/run-planner.git
cd run-planner
~~~
## Environment & secrets
~~~bash
cp .env.example .env
# Edit .env for local dev
# DATABASE_URL=sqlite:///instance/app.db
# or: postgresql+psycopg://user:pass@db:5432/runplanner
~~~
## Docker Compose (single source of truth)
~~~bash
docker compose build
docker compose up -d
# Migrations
docker compose run --rm app alembic upgrade head
~~~
## Editor
From repo in WSL: `code .` (Remote‑WSL). Use Black + isort; consider pre‑commit below.

## Pre‑commit hooks (optional but encouraged)
~~~bash
python3 -m pip install --user pre-commit
pre-commit install -t pre-commit -t pre-push
~~~
