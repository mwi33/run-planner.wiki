```bash
# Clean containers (keep volumes)
docker compose down


# Nuke volumes too (cold start)
docker compose down -v


# Recreate DB from scratch
rm -rf instance/
docker compose down -v
docker compose up -d
docker compose run --rm app alembic upgrade head


# Interactive shell in app container
docker compose run --rm app bash


# Auto-generate migration after model change
docker compose run --rm app alembic revision --autogenerate -m "add session table"


# Format & lint everything
pre-commit run --all-files


# Create PR from CLI
gh pr create --base main --head "$BR" --fill --draft
```