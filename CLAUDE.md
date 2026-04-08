# CLAUDE.md — VS Code for Finance

## Project Overview

**VS Code for Finance** is a purpose-built fork of Visual Studio Code optimized for finance professionals. It integrates Claude Code as a first-class AI assistant and ships with tooling, extensions, and workflows tailored to quantitative analysis, financial modeling, market data, and regulatory compliance.

The goal: make this the single preferred development environment for anyone working in finance — from quants and portfolio managers to risk engineers and fintech developers.

---

## Vision & Goals

1. **Claude Code as the core AI layer** — Claude Code powers code generation, data analysis, document review, and conversational finance workflows directly inside the editor.
2. **Finance-first defaults** — Pre-configured for Python (pandas, numpy, scipy), R, SQL, and common finance libraries (QuantLib, zipline, backtrader, yfinance, etc.).
3. **Built-in financial data tooling** — Native support for connecting to market data APIs, viewing time-series data, and rendering financial charts without leaving the editor.
4. **Compliance & security hardened** — Designed with audit trails, data-loss prevention awareness, and support for air-gapped/on-prem deployments common in regulated environments.
5. **Feature validation** — Systematically track which features work vs. don't work so we ship only what's reliable.

---

## Target Users

| Persona | Key Needs |
|---|---|
| **Quant Developer** | Backtesting frameworks, fast NumPy/pandas workflows, LaTeX for papers |
| **Portfolio Manager** | Dashboard views, portfolio analytics, natural-language queries over holdings |
| **Risk Engineer** | Stress testing tools, VaR calculations, regulatory report generation |
| **Financial Analyst** | Excel ↔ Python interop, financial statement parsing, charting |
| **Fintech Developer** | API development, payment system integration, compliance checks |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│              VS Code for Finance                │
│                                                 │
│  ┌──────────────┐  ┌────────────────────────┐   │
│  │  VS Code Core│  │  Finance Extension Pack │   │
│  │  (fork)      │  │  - Market Data Viewer   │   │
│  │              │  │  - Portfolio Dashboard   │   │
│  │              │  │  - Excel/CSV Inspector   │   │
│  │              │  │  - Financial Charts      │   │
│  └──────┬───────┘  └───────────┬────────────┘   │
│         │                      │                 │
│  ┌──────┴──────────────────────┴──────────┐      │
│  │         Claude Code Integration        │      │
│  │  - AI-assisted financial modeling      │      │
│  │  - Natural-language data queries       │      │
│  │  - Code gen for finance libraries      │      │
│  │  - Document & regulation analysis      │      │
│  │  - Compliance review suggestions       │      │
│  └────────────────────────────────────────┘      │
│                                                 │
│  ┌────────────────────────────────────────┐      │
│  │         Data & API Layer               │      │
│  │  - Market data connectors (REST/WS)    │      │
│  │  - Database integrations (SQL/NoSQL)   │      │
│  │  - Bloomberg/Refinitiv adapters        │      │
│  └────────────────────────────────────────┘      │
└─────────────────────────────────────────────────┘
```

---

## Feature Tracker

Use this table to track what works, what's in progress, and what doesn't work yet. Update as features are built and tested.

### Core Editor Features

| Feature | Status | Notes |
|---|---|---|
| VS Code fork builds and runs | `NOT STARTED` | Need to set up build pipeline from upstream |
| Custom branding (splash, icons, name) | `NOT STARTED` | |
| Finance-specific default settings | `NOT STARTED` | Font, theme, file associations |
| Startup performance on large datasets | `NOT STARTED` | Benchmark with real finance workloads |

### Claude Code Integration

| Feature | Status | Notes |
|---|---|---|
| Claude Code extension installed by default | `NOT STARTED` | Bundle with the fork |
| Finance-aware system prompts | `NOT STARTED` | Custom prompts for financial context |
| Natural-language → pandas/SQL code gen | `NOT STARTED` | "Show me AAPL returns for last 5 years" |
| Financial document parsing (10-K, 10-Q) | `NOT STARTED` | PDF/EDGAR ingestion via Claude |
| Portfolio analysis conversations | `NOT STARTED` | Ask questions about holdings data |
| Risk metric calculations via chat | `NOT STARTED` | VaR, Sharpe, drawdown on demand |
| Compliance/regulation Q&A | `NOT STARTED` | Query SEC rules, Basel III, MiFID II |

### Finance Extensions

| Feature | Status | Notes |
|---|---|---|
| Market Data Viewer panel | `NOT STARTED` | Real-time quotes, watchlists |
| Financial charting (candlestick, OHLCV) | `NOT STARTED` | Inline chart rendering |
| Excel/CSV data inspector | `NOT STARTED` | Preview and query tabular data |
| Portfolio dashboard sidebar | `NOT STARTED` | Holdings, P&L, allocation views |
| Jupyter notebook finance templates | `NOT STARTED` | Pre-built notebooks for common analyses |
| Bloomberg Terminal keybindings mode | `NOT STARTED` | Familiar shortcuts for Bloomberg users |

### Data & Connectivity

| Feature | Status | Notes |
|---|---|---|
| Yahoo Finance API connector | `NOT STARTED` | Via yfinance |
| Alpha Vantage integration | `NOT STARTED` | |
| Bloomberg B-PIPE / BLPAPI | `NOT STARTED` | Requires Bloomberg license |
| Refinitiv/LSEG Eikon connector | `NOT STARTED` | |
| SQL database explorer (finance schemas) | `NOT STARTED` | |
| EDGAR/SEC filing fetcher | `NOT STARTED` | |

### Developer Experience

| Feature | Status | Notes |
|---|---|---|
| Python finance environment auto-setup | `NOT STARTED` | venv with pandas, numpy, etc. |
| Linting rules for finance code patterns | `NOT STARTED` | Decimal precision, timezone handling |
| Backtesting runner integration | `NOT STARTED` | Run backtests from the editor |
| LaTeX support for quant papers | `NOT STARTED` | |
| Git workflow for regulated environments | `NOT STARTED` | Audit-friendly commit templates |

### Compliance & Security

| Feature | Status | Notes |
|---|---|---|
| Audit logging for AI interactions | `NOT STARTED` | Log all Claude Code queries/responses |
| PII/sensitive data detection in code | `NOT STARTED` | Warn before committing sensitive data |
| Air-gapped deployment support | `NOT STARTED` | On-prem Claude via Anthropic enterprise |
| Data residency controls | `NOT STARTED` | Ensure data stays in approved regions |
| SOC 2 / ISO 27001 alignment | `NOT STARTED` | Document compliance posture |

---

## Development Guidelines

### Repository Structure (Planned)

```
VS-Code-for-Finance/
├── CLAUDE.md                  # This file — project brain
├── README.md                  # Public-facing docs
├── src/
│   ├── core/                  # VS Code fork customizations
│   ├── extensions/
│   │   ├── market-data/       # Market data viewer extension
│   │   ├── portfolio/         # Portfolio dashboard extension
│   │   ├── charts/            # Financial charting extension
│   │   ├── data-inspector/    # Excel/CSV inspector extension
│   │   └── claude-finance/    # Claude Code finance prompts & tools
│   └── themes/                # Finance-optimized themes
├── config/
│   ├── default-settings.json  # Finance-first editor defaults
│   ├── keybindings.json       # Bloomberg-style keybindings
│   └── snippets/              # Finance code snippets
├── templates/
│   └── notebooks/             # Jupyter notebook templates
├── scripts/
│   ├── build.sh               # Build the fork
│   ├── setup-env.sh           # Set up Python finance env
│   └── test.sh                # Run test suite
├── docs/
│   ├── features.md            # Detailed feature documentation
│   ├── compliance.md          # Compliance & security docs
│   └── user-guide.md          # End-user guide
└── tests/
    ├── extensions/             # Extension tests
    └── integration/            # Integration tests
```

### Branching Strategy

- `main` — stable, release-ready
- `develop` — integration branch
- `feature/*` — individual features
- `claude/*` — Claude Code task branches

### Coding Standards

- **Python**: Follow PEP 8; use `decimal.Decimal` for monetary values (never float); always handle timezones explicitly
- **TypeScript** (extensions): Strict mode, ESLint with recommended rules
- **Testing**: Every feature needs unit tests; finance calculations need property-based tests
- **Documentation**: Update the feature tracker in this file when feature status changes

### How to Validate Features

When testing a feature, update its status in the tracker above:
- `NOT STARTED` — No work done yet
- `IN PROGRESS` — Actively being built
- `WORKS` — Tested and confirmed working
- `PARTIAL` — Partially working, with notes on what's broken
- `BROKEN` — Does not work, needs investigation
- `BLOCKED` — Waiting on external dependency or decision

---

## Priority Roadmap

### Phase 1 — Foundation
1. Get VS Code fork building from source
2. Apply custom branding
3. Bundle Claude Code extension
4. Set up finance-specific default settings and themes
5. Create Python finance environment auto-setup script

### Phase 2 — Core Finance Features
1. Build Market Data Viewer panel (start with Yahoo Finance)
2. Build Excel/CSV data inspector
3. Create finance-aware Claude Code prompts
4. Add financial charting (candlestick, line, OHLCV)
5. Build Jupyter notebook templates for common analyses

### Phase 3 — Advanced Integration
1. Portfolio dashboard with holdings & P&L
2. Natural-language → pandas/SQL code generation
3. SEC filing fetcher and document analysis
4. Backtesting runner integration
5. Bloomberg-style keybindings

### Phase 4 — Enterprise & Compliance
1. Audit logging for all AI interactions
2. PII/sensitive data detection
3. Air-gapped deployment packaging
4. Data residency controls
5. Compliance documentation (SOC 2, ISO 27001)

---

## Quick Reference for Claude Code

When working in this repo, Claude Code should:
- **Always check the feature tracker** above before starting work on a feature
- **Update feature status** when starting or completing work
- **Use `decimal.Decimal`** for any monetary calculations, never `float`
- **Handle timezones explicitly** — finance data is timezone-sensitive
- **Prefer pandas DataFrames** for tabular financial data
- **Write tests** for any financial calculations (edge cases matter in finance)
- **Never hardcode API keys** — use environment variables or secret managers
- **Flag compliance concerns** — if a feature could have regulatory implications, note it
