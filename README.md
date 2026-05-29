# CoFounder

Database migration management for the Supabase-backed CoFounder application.

This repository is the **source of truth for database schema changes**. SQL
migrations live under [`supabase/migrations/`](supabase/migrations/) and are
applied to preview, staging, and production databases through the GitHub
Actions workflows in [`.github/workflows/`](.github/workflows/). The actual
migration execution is delegated to the Superoptimizers backend API, which the
workflows authenticate to with short-lived GitHub OIDC tokens (no long-lived
database credentials are stored in the repo).

## How it works

```
 PR opened ──► sql-migration-lint        (validate filenames + RLS)
         └──► protect-supabase-migrations (block edits to applied migrations)
         └──► preview-db-branch           (spin up a throwaway preview DB)

 PR merged to main ──► staging-db-migration          (apply to staging)
                  └──► staging-db-migration-rollback (undo on revert PRs)

 push to prod ──► prod-db-migration       (apply to production)
```

## Migrations

Migrations are plain SQL files in `supabase/migrations/` named:

```
YYYYMMDDHHMMSS_short_description.sql
```

- The 14-digit timestamp prefix determines apply order.
- Use lowercase letters, numbers, underscores, and hyphens in the description.
- Generate new files with `supabase migration new <description>` so the
  timestamp sorts after existing history.

### Rules enforced by CI

- **Filename format** – must match `YYYYMMDDHHMMSS_description.sql`.
- **Forward-only** – an added migration's timestamp must be unique and newer
  than every migration already on the base branch.
- **No empty files** – a migration must contain SQL.
- **Row Level Security** – every `CREATE TABLE` (excluding `TEMP` tables and
  `pg_`/`_`-prefixed system tables) must be paired with
  `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`. To intentionally skip this check
  for a specific table, add a comment on or directly above the statement:

  ```sql
  -- rls-lint: disable
  CREATE TABLE public.example (id bigint primary key);
  ```

- **Immutability** – applied migration files cannot be deleted or renamed.
  Make schema changes with a new forward migration instead.

## Workflows

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `sql-migration-lint.yml` | PR touching `*.sql` | Validates filenames, ordering, and RLS. |
| `protect-supabase-migrations.yml` | PR touching migrations | Blocks deleting/renaming applied migrations. |
| `preview-db-branch.yml` | PR (base `main`) touching migrations | Requests a preview DB branch from the backend. |
| `staging-db-migration.yml` | PR merged into `main` | Applies migrations to staging. |
| `staging-db-migration-rollback.yml` | Revert PR merged into `main` | Rolls back migrations removed by a revert. |
| `prod-db-migration.yml` | push to `prod` | Applies migrations to production. |
| `workflow-lint.yml` | PR/push touching workflows | Lints the workflows (yamllint + actionlint). |

### Backend configuration

The migration workflows call the Superoptimizers backend. The base URL defaults
to `https://api.superoptimizers.cofounder.co` and can be overridden with the
repository/organization variable `BACKEND_URL`. The OIDC audience is derived
from that URL (host without the `https://` scheme).

Migration jobs run on self-hosted runners labelled `superoptimizers`; the
declared labels are listed in [`.github/actionlint.yaml`](.github/actionlint.yaml).

## Linting locally

```bash
# YAML style
pip install yamllint
yamllint .

# GitHub Actions + embedded shell (shellcheck)
actionlint
```
