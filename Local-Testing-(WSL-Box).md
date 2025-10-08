## Fast dev loop
```bash
# (re)build & run
docker compose up -d --build
# tests
docker compose run --rm app pytest -q
# models changed? create & apply migration
docker compose run --rm app alembic revision --autogenerate -m "<why>"
docker compose run --rm app alembic upgrade head
```
## Quality checks
```bash
pre-commit run --all-files
curl -f http://localhost:8000/health || true
```
## Troubleshooting
*  `no such command 'db'` → use Alembic directly: `alembic upgrade head`.
*  `invalid sqlite url` → `sqlite:///instance/app.db` (3 slashes) or valid Postgres URL.
*  Ensure project is under `/home/<you>/…`, not `/mnt/c/…` for performance & file‑watchers.