# Ora2Pg overview

[Ora2Pg](https://ora2pg.darold.net/) is the conversion and export tool used by
the framework to assess Oracle schemas and generate PostgreSQL-oriented
objects and data. The Ansible project orchestrates Ora2Pg; it does not make
every Oracle feature automatically compatible with PostgreSQL.

## How the framework uses Ora2Pg

- **Assessment:** requests `SHOW_TABLE`, `SHOW_COLUMN`, and `SHOW_REPORT`.
- **Schema export:** requests object types including types, sequences, tables,
  functions, procedures, packages, views, materialized views, triggers,
  partitions, tablespaces, database links, synonyms, directories, grants, and
  sequence values.
- **Data load:** uses Ora2Pg `COPY` output for tables already present in the
  target.
- **Validation:** can request `TEST_COUNT`; PostgreSQL counts are collected
  separately by the framework.

`ASSESSMENT` does not use a PostgreSQL connection. `SCHEMA`, `DATA`, and
`FULL` have different target requirements; see
[Migration process](migration-process.md).

## Configuration highlights

The source project's Ora2Pg template supplies connection DSNs, the Oracle
schema, and (when applicable) the target schema and search path. It also uses
per-object output settings, stops on errors, and sets `TRUNCATE_TABLE 0`.
Schema mappings can map an Oracle schema to a different PostgreSQL schema;
unmapped names are converted to lowercase.

The [example configuration](../examples/ora2pg/ora2pg.conf.example) contains
placeholders only. In an actual execution, the framework renders the
configuration from variables. The generated file contains connection
credentials in plain text on the migration host, so its permissions and
retention require special care.

## Conversion is not certification

Ora2Pg output must be reviewed and tested. PL/SQL packages, Oracle-specific
types, database links, privileges, extensions, dependencies, sequence state,
and application semantics can require manual work. A successful export or
load is not proof of data equality or functional compatibility.
