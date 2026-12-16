# AWX integration

AWX can be used as the Ansible control plane for the executable project. This
community repository is documentation-only; point AWX at the
[source repository](https://github.com/dbmigratelab/oracle-postgresql-migration)
for playbooks, roles, and templates.

## Suggested setup

1. Create an AWX **Project** from the source repository and sync it.
2. Create an **Inventory** whose `migration_servers` group contains the
   migration host. Use a single selected host per migration job.
3. Configure the required machine/SSH credential for that host.
4. Provide Oracle and PostgreSQL secrets with an approved AWX Vault credential
   or encrypted variables file. Do not store plaintext passwords in Project
   files, inventory variables, job-template extra vars, or survey defaults.
5. Create separate **Job Templates** for precheck, assessment, schema
   migration, data migration, full migration, and validation. Select each
   corresponding playbook from the source repository.
6. Limit who can launch production jobs and edit inventories or credentials.
   Test the full workflow against non-production systems first.

## Job variables and artifacts

For the generic migration playbook, set `migration_type` to one of
`ASSESSMENT`, `SCHEMA`, `DATA`, or `FULL` through controlled job-template
variables. The specialized playbooks set defaults; extra variables can
override them. Prefer separate templates and approvals for materially
different operations instead of exposing unrestricted user input.

The playbooks mark credential-bearing tasks with `no_log`, but AWX controls
and external integrations still need appropriate access restrictions.
Ora2Pg reports and exports are written to `migration_home/<schema>/` on the
remote migration host; they are not automatically published as AWX artifacts.
Define a secured collection and retention process if operators need to
retrieve them. Do not attach raw reports or exports to broadly visible jobs.

AWX deployment details depend on the installed AWX and Ansible versions.
Validate credentials, inventory resolution, network access, and cleanup
behavior in a representative non-production environment.
