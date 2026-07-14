# Data Topology

Static source snapshot: 2026-07-14. Evidence: tracked `fe-ai-writer` `main@4494b2d2`. No live database state or credentials inspected.

## PostgreSQL

| Logical domain | Primary application | Confirmed cross-domain readers |
|---|---|---|
| Multi-tenant per-user DB | `backend/services/database.py` | All backend services via SQLAlchemy |

Architecture: each user gets a **separate SQLite DB file** in their workspace directory. PostgreSQL used in production via `DATABASE_URL` env var. `backend/database.py` manages engine caching per user for multi-tenant support.

Database access uses `SQLAlchemy` with `declarative_base`. 27+ model files in `backend/models/`.

### Migration approach

No Alembic or Django-style migration framework. Raw SQL scripts in `backend/database/migrations/`:

- `006_add_exa_provider.sql`
- `add_business_info_table.sql`
- `add_persona_data_table.sql`
- `add_user_id_to_task_execution_logs.sql`
- `create_blog_writer_tasks.sql`
- `update_onboarding_user_id_to_string.sql`

## Redis

Redis used for caching. Connection configured via `REDIS_URL` env var. `backend/services/cache/` wraps Redis access.

## Workspace filesystem

Per-user workspace directories contain:

- SQLite DB files (multi-tenant)
- Generated content (blog drafts, podcast scripts, images)
- OAuth token files
- Research data and crawled content

## Compatibility policy

- Schema changes must remain backward compatible through rollout window.
- No cross-database transactions assumed atomic.
- Per-user SQLite isolation means no cross-tenant data risk.
- Raw SQL migrations require manual execution; no automated migration runner.
