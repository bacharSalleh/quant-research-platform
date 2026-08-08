# Development Roadmap

The roadmap is designed as a 16-week intensive portfolio program with approximately
15 focused hours per week.

## Weeks 1-5 — Research platform foundation

- [x] Repository structure, dependency boundaries, and CI
- [ ] Market-data domain model and schema validation
- [ ] UTC calendars, missing-data policy, and Parquet storage
- [ ] Event-driven replay and portfolio accounting
- [ ] Commission, spread, slippage, and fill models
- [ ] Reproducible experiment configuration and artifact manifests
- [ ] Chronological and rolling walk-forward evaluation
- [ ] Benchmarking and performance attribution

## Weeks 6-10 — Systematic equities case study

- [ ] Point-in-time equity universe and adjustment policy
- [ ] Published cross-sectional momentum specification
- [ ] Monthly portfolio rebalancing
- [ ] Exposure, sector, concentration, and turnover constraints
- [ ] Cost and capacity analysis
- [ ] Factor exposure and benchmark-relative attribution
- [ ] Research report documenting assumptions and limitations

## Weeks 11-14 — Execution simulation

- [ ] Order, cancel, replace, reject, and fill events
- [ ] Market and limit orders with partial fills
- [ ] Simplified price-time-priority order book
- [ ] Latency, queue-position, and market-impact models
- [ ] Arrival price, VWAP, slippage, and implementation shortfall
- [ ] Property-based accounting and order-state tests
- [ ] Profiling report and optional native performance module

## Weeks 15-16 — Interview preparation

- [ ] Architecture case study for each major subsystem
- [ ] Python, NumPy, concurrency, SQL, and system-design practice
- [ ] Probability, statistics, portfolio, and market-microstructure practice
- [ ] Timed coding exercises with complexity analysis
- [ ] CV and project summaries aligned with Quant Developer roles

## Delivery standard

Every milestone requires a written specification, automated tests, strict type and lint
checks, reproducible commands, updated documentation, and a reviewed pull request.
