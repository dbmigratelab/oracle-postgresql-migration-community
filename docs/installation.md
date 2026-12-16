# Installation and prerequisites

This community repository contains documentation and examples only. To
install and run the framework, use the
[source repository](https://github.com/dbmigratelab/oracle-postgresql-migration).

## Prerequisites

- Ansible on the control node and SSH access to one host in the
  `migration_servers` group for each run.
- On that migration host: Ora2Pg, Perl, `DBD::Oracle`, a working Oracle client
  and Oracle environment.
- For modes that use PostgreSQL: `DBD::Pg`, the `psql` client, and network
  connectivity to the target. `ASSESSMENT` does not require `DBD::Pg` or `psql`.
- An existing PostgreSQL database and users, Oracle read privileges, and
  PostgreSQL privileges for the chosen operations.
- Tested backups and a validated restoration procedure.

The framework does not automatically create or drop databases or roles.
Automatic package installation is disabled by default; package names and
installation steps depend on the migration host's operating system.

## Get the executable project

```bash
git clone https://github.com/dbmigratelab/oracle-postgresql-migration.git
cd oracle-postgresql-migration
```

Configure one of the source repository's example inventories and
`vars/migration.yml`. Replace all sample connection values with environment
specific values. The examples in this community repository are references;
they are not loaded automatically by the executable project.

## Store credentials securely

Create an encrypted variable file outside the repository:

```bash
ansible-vault create /secure/path/migration-vault.yml
```

Add the Oracle and PostgreSQL passwords to that encrypted file, using the
variable names expected by the source project. Do not put credentials in
inventories, committed variable files, shell history, or command-line extra
variables. Supply the encrypted file to Ansible with `-e
@/secure/path/migration-vault.yml --ask-vault-pass`, or use an approved Vault
credential mechanism in an automation platform.

The deployed Ora2Pg configuration contains credentials in plain text on the
migration host. The framework restricts its directory and file permissions;
also restrict access to the execution account and remove temporary
configurations according to local policy. Protect reports and exports as
potentially sensitive data.

## Run prechecks and choose a mode

From the source repository root, adapt the inventory and Vault-file paths:

```bash
ansible-playbook -i inventories/dev/hosts.yml playbooks/precheck.yml \
  -e @/secure/path/migration-vault.yml --ask-vault-pass

ansible-playbook -i inventories/dev/hosts.yml playbooks/assessment.yml \
  -e @/secure/path/migration-vault.yml --ask-vault-pass
```

Use the specialized playbooks for `SCHEMA`, `DATA`, and validation, or run
`playbooks/migration.yml` with an explicit `migration_type` extra variable.
See the [migration process](migration-process.md) for mode semantics and
execution order. Review the
[source README](https://github.com/dbmigratelab/oracle-postgresql-migration#execution)
for the complete command list.
