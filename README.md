# Oracle to PostgreSQL Migration Community

**Public documentation and examples for the DBMigrateLab Oracle-to-PostgreSQL Migration Framework.**

Developed by **Josselin Joly**, Database Administrator (Oracle / PostgreSQL).

## About the project

DBMigrateLab Oracle-to-PostgreSQL Migration Framework is an automation solution designed to standardize and orchestrate database migration operations using Ansible and Ora2Pg.

This Community repository provides public documentation, architecture descriptions and illustrative configuration examples.

> **Documentation-only repository.** This repository does not include runnable playbooks, roles, or migration scripts. The maintained implementation is available in the private repository:
> [dbmigratelab/oracle-postgresql-migration](https://github.com/dbmigratelab/oracle-postgresql-migration).

## What the framework does

The framework coordinates Oracle database assessments, schema exports, data loading through PostgreSQL `COPY`, and post-migration checks.

It is designed to run on a migration server with access to both the Oracle source and PostgreSQL target.

The framework does not create or drop databases or users, provide continuous replication, or guarantee functional compatibility after conversion.

## Migration modes

| Mode | Purpose |
|---|---|
| `ASSESSMENT` | Generate Ora2Pg assessment reports without connecting to PostgreSQL. |
| `SCHEMA` | Export and apply schema objects without loading data. |
| `DATA` | Load data into existing target tables without creating schema objects. |
| `FULL` | Run the complete migration workflow. |

Review the operational limitations in [Migration process](docs/migration-process.md) before planning an execution.

## Documentation

- [Architecture](docs/architecture.md)
- [Installation and prerequisites](docs/installation.md)
- [Migration process and operational cautions](docs/migration-process.md)
- [AWX integration](docs/awx-integration.md)
- [Ora2Pg overview](docs/ora2pg-overview.md)
- [Migration workflow diagram](diagrams/migration-workflow.md)
- [Contribution guide](CONTRIBUTING.md)

### Configuration examples

These files are illustrative documentation aids, not deployment-ready configurations:

- [Ora2Pg configuration](examples/ora2pg/ora2pg.conf.example)
- [Ansible inventory](examples/ansible/inventory.example.yml)
- [Migration variables](examples/variables/migration.example.yml)

## Important operational cautions

- Back up the target database and test its restoration procedure before migrating.
- `DATA` does not truncate target tables. Reruns can create duplicates or fail on constraints. It is not incremental synchronization.
- `DATA` alone does not resynchronize sequences.
- `SCHEMA` and `FULL` are not idempotent. Failed runs can leave partial changes.
- A successful exit status does not establish data equality or application compatibility. Compare reports and run application-level tests.
- Store credentials outside the repository using Ansible Vault. Restrict access to Ora2Pg configuration files containing credentials.

## Project maintainer

**Josselin Joly**

Database Administrator – Oracle / PostgreSQL

Creator and maintainer of the DBMigrateLab Oracle-to-PostgreSQL Migration Framework.

**
