# Contributing

Thanks for helping improve the Oracle-to-PostgreSQL migration documentation.

## Where to contribute

This repository is for public-facing documentation and sanitized examples.
Submit documentation changes here. Changes to the executable Ansible
framework, migration behavior, or its tests belong in the
[source repository](https://github.com/dbmigratelab/oracle-postgresql-migration).

## Guidelines

- Keep examples generic and clearly mark placeholders.
- Never add credentials, Vault ciphertext, production hostnames, database
  exports, reports, or other sensitive material.
- Describe limitations and operational risks accurately; do not imply that
  successful orchestration guarantees correct or complete migration.
- Keep links relative where they point to files in this repository.
- Preserve the Apache-2.0 license and existing attribution.

## Before submitting

For documentation-only changes, check Markdown formatting, local links, and
that the published file tree remains limited to the documentation and examples
described in the README.

For implementation changes in the source repository, follow its contribution
instructions and run its smoke tests (`bash tests/smoke.sh`) where applicable.
