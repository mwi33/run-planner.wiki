# Do
*  Keep sources in Linux FS (e.g., `~/code/run-planner`).
*  Use `docker compose` (modern plugin), not legacy `docker-compose` binary.
*  Persist DB/data via named volumes in `docker-compose.yaml`.
*  Store config in `.env`; never commit secrets.
*  Run Alembic for every schema change.
# Don't
*  Don’t develop under `/mnt/c/...` (slow I/O & flaky file watchers).
*  Don’t keep both `compose.yaml` and `docker-compose.yaml` divergent; pick one (we use `docker-compose.yaml`).
*  Don’t commit `.env` or local SQLite DBs.