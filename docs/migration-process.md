# Migration process

Treat a migration as a controlled operational change. The framework
orchestrates Ora2Pg and SQL execution; it does not replace assessment,
application testing, reconciliation, or a rollback plan.

## 1. Prepare

- Confirm Oracle and PostgreSQL connectivity, client libraries, privileges,
  schema mappings, and the Ora2Pg version on the migration host.
- Create the PostgreSQL database and users in advance.
- Back up the target and prove that restoration works.
- Define a migration window, a recovery plan, and how application writes will
  be paused or coordinated. The framework does not provide continuous
  replication.
- Protect the Vault file, remote configuration, reports, exports, and logs.

Run `playbooks/precheck.yml` from the
[source repository](https://github.com/dbmigratelab/oracle-postgresql-migration)
before a migration. In `DATA` mode, the precheck requires at least one target
table per schema; it does not verify that every target table and column matches
the source.

## 2. Assess

Run `playbooks/assessment.yml` and review the Ora2Pg table, column, and HTML
assessment reports for each schema. Identify conversion issues, cross-schema
dependencies, required extensions, and application changes before applying
objects or loading data. Assessment does not connect to PostgreSQL.

## 3. Select a migration mode

| Mode | Operations |
| --- | --- |
| `ASSESSMENT` | Ora2Pg `SHOW_TABLE`, `SHOW_COLUMN`, and `SHOW_REPORT`; no PostgreSQL connection. |
| `SCHEMA` | Export and apply schema objects and constraints; no data `COPY`. |
| `DATA` | Load data with `COPY` into existing target tables; no schema/object creation. |
| `FULL` | Assessment, schema export/application, data `COPY`, indexes and constraints, then remaining objects. |

The specialized source playbooks set a default mode. An explicit
`migration_type` extra variable can override the default. Review the generated
SQL and Ora2Pg output; packages, PL/SQL, triggers, links, privileges,
extensions, object dependencies, and other Oracle-specific features may need
manual conversion or ordering.

## 4. Validate and cut over

Review the reports and compare source and target counts. `DATA` and `FULL`
record Ora2Pg `TEST_COUNT` results and PostgreSQL counts; `SCHEMA` records
PostgreSQL counts only. Count comparisons can be affected by concurrent
changes, so coordinate source and target writes while validating.

Check invalid objects, sequence values, constraints, application behavior,
performance, and business-level correctness. Update PostgreSQL statistics and
proceed with cutover only when the agreed acceptance criteria are met.

## Operational limits

- `DATA` uses `TRUNCATE_TABLE 0`: it adds rows to existing tables without
  clearing them. A rerun may duplicate rows or fail on constraints. It is not
  incremental synchronization.
- `DATA` alone does not resynchronize sequences.
- `SCHEMA` and `FULL` are not idempotent. A failed run can leave partial
  objects or data; there is no automatic rollback.
- The framework stops on errors returned by its commands and `psql`, but a
  successful exit code does not prove complete data equality or application
  compatibility.
- Review the exact deployed version and its
  [migration procedure](https://github.com/dbmigratelab/oracle-postgresql-migration/blob/main/docs/migration_procedure.md)
  before execution.
