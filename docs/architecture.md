# Architecture

The platform separates research logic from data access, portfolio accounting, and
execution. Dependencies point toward stable domain contracts rather than infrastructure.

```mermaid
flowchart LR
    Sources["Market data sources"] --> Data["Data validation and storage"]
    Data --> Research["Research and features"]
    Research --> Backtesting["Historical simulation"]
    Backtesting --> Portfolio["Portfolio and risk"]
    Portfolio --> Execution["Execution simulation"]
    Execution --> Reporting["Attribution and reports"]
```

## Modules

### Data

Owns schemas, calendars, adjustments, point-in-time validation, storage, and replay.
It must not depend on strategy or portfolio code.

### Research

Owns features, signals, experiment definitions, and statistical evaluation. Research
outputs are immutable specifications consumed by backtesting.

### Backtesting

Owns clocks, event ordering, portfolio accounting, and simulation state. It cannot read
future observations or silently fill missing data.

### Portfolio

Owns position sizing, allocation, exposure constraints, turnover limits, and risk
measurement independently of any individual strategy.

### Execution

Owns order state, transaction costs, fills, latency, and market-impact assumptions.

### Reporting

Owns metrics, attribution, diagnostics, and versioned research artifacts. Reports must
contain enough metadata to reproduce an experiment.

## Engineering requirements

- Timezone-aware timestamps and explicit trading calendars
- Deterministic replay for identical inputs and configuration
- Point-in-time inputs with no future-data access
- Immutable experiment configuration and versioned outputs
- Double-entry portfolio accounting with tested invariants
- Explicit commission, spread, slippage, and impact assumptions
- Structured logs and auditable order/fill events
- Strict typing, automated tests, and continuous integration
