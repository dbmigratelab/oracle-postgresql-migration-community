# Architecture

The framework uses Ansible as the control plane and Ora2Pg on a migration
server. For each execution, Ansible targets a single host in the
`migration_servers` inventory group. That host must be able to reach the
Oracle source and, except for `ASSESSMENT`, the PostgreSQL target.

## Components

1. **Ansible control node** — reads the inventory and migration variables,
   validates inputs, connects to the selected migration server, and runs the
   orchestration playbooks.
2. **Migration server** — runs Ora2Pg, Perl with the required DBI drivers, the
   Oracle client/environment, and (for target operations) the `psql` client.
   Ora2Pg configuration, exports, and reports are created on this server.
3. **Oracle source** — provides the schemas and data to be assessed or migrated.
   The configured Oracle account needs the required read privileges.
4. **PostgreSQL target** — must already have the database and migration users.
   The migration account needs privileges for the selected operations.

## Orchestration responsibilities

The source project separates input validation, dependency checks, Oracle and
PostgreSQL prechecks, migration setup, migration execution, and validation.
It creates a per-schema Ora2Pg configuration and executes the migration
workflow on the migration server. Prechecks and the selected mode determine
whether PostgreSQL access and target-table checks are required.

Ora2Pg configuration files are deployed with restrictive permissions because
they contain credentials in plain text. Reports and exports may contain
sensitive data and remain on the remote migration server under
`migration_home/<schema>/`; plan their access, collection, retention, and
cleanup accordingly.

See the [workflow diagram](../diagrams/migration-workflow.md) and the
[source repository](https://github.com/dbmigratelab/oracle-postgresql-migration)
for the executable implementation.
