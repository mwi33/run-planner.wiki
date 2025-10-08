# Review
## As author
1.  Address review comments with code or explanation.
2.  Keep branch current with main and CI green:
```bash
git fetch origin
git switch "$BR"
git merge --ff-only origin/main # or: git rebase origin/main
# resolve, test, push
```
## As reviewer
1.  Pull and test locally if needed:
```bash
git fetch origin
git switch -c review/<slug> --track origin/feat/<slug>
docker compose up -d
docker compose run --rm app alembic upgrade head
pytest -q
```
# Merge
1.  When approvals + green CI: Squash & merge into main.
2.  Delete feature branch on GitHub.
## Post‑merge
```bash
git fetch origin
git switch main
git pull --ff-only
# optional release tags from main when needed
```