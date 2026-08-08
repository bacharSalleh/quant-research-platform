# Quant Research Platform

Python infrastructure for market data, reproducible quantitative research,
backtesting, portfolio construction, and execution simulation.

## Scope

- Point-in-time market-data ingestion and validation
- Reproducible research experiments
- Event-driven and vectorized backtesting
- Portfolio construction and risk controls
- Transaction-cost and execution modeling
- Performance attribution and reporting

The project is under active development. No component is intended for live trading
until its assumptions and operational controls have been independently validated.

## Repository structure

```text
src/quant_research_platform/
├── data/          Market-data contracts, validation, and storage
├── research/      Experiments, features, and statistical evaluation
├── backtesting/   Historical simulation and accounting
├── portfolio/     Allocation, constraints, and risk
├── execution/     Orders, fills, costs, and execution simulation
└── reporting/     Metrics, attribution, and research artifacts
```

Design decisions and dependency boundaries are documented in
[docs/architecture.md](docs/architecture.md). The implementation schedule is in
[docs/roadmap.md](docs/roadmap.md).

## Development

Requirements:

- Python 3.13
- [uv](https://docs.astral.sh/uv/)

Install the locked environment:

```shell
uv sync --frozen --all-groups
```

Run the quality gate:

```shell
uv run ruff format --check .
uv run ruff check .
uv run pyright
uv run pytest
```

Generated data, reports, artifacts, logs, credentials, and editor configuration are
excluded from version control.
