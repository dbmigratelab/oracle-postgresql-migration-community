# Migration workflow

The diagram shows the high-level sequence. Select one migration mode for a
controlled execution; `ASSESSMENT` is a standalone analysis path.

```mermaid
flowchart TD
    A[Plan, backup, configure access] --> B[Precheck]
    B --> C{Choose mode}
    C -->|ASSESSMENT| D[Ora2Pg reports]
    D --> V[Review and validate]
    C -->|SCHEMA| E[Export schema objects]
    E --> F[Apply base objects and constraints]
    F --> V
    C -->|DATA| G[Check existing target tables]
    G --> H[Load data with COPY]
    H --> I[Collect counts]
    I --> V
    C -->|FULL| J[Assessment and schema export]
    J --> K[Apply base objects]
    K --> L[Load data with COPY]
    L --> M[Apply indexes, constraints, remaining objects]
    M --> I
    V --> N[Application checks and cutover decision]
```

`DATA` does not clear target tables, and no mode supplies automatic rollback.
See [Migration process](../docs/migration-process.md) before execution.
