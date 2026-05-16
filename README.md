# Filings-to-Alpha

LLM-powered SEC filings intelligence for quant research.


LLM-powered SEC filings intelligence for quant research.

This project builds an end-to-end LLM engineering and quantitative research pipeline that converts SEC 10-K and 10-Q filings into evidence-backed narrative factors, then evaluates whether those factors help explain future cross-sectional equity returns.

```text
Financial documents → LLM extraction → quant signals → backtest → factor attribution → dashboard
```

## Project status

This repository is currently in active development.

The first objective is to build a reproducible MVP covering:

- SEC filing ingestion
- 10-K and 10-Q parsing
- MD&A and Risk Factors extraction
- structured LLM scoring with textual evidence
- narrative factor construction
- lexical and fundamental baselines
- cross-sectional long/short backtesting
- anti-lookahead controls
- Fama-French factor attribution
- Streamlit dashboard

## Why this project?

Financial filings contain rich qualitative information that is difficult to transform into systematic signals.

The goal of this project is not to build a trading bot.

The goal is to build a research system that can:

1. ingest public financial documents,
2. extract economically meaningful narrative information,
3. transform that information into structured quantitative features,
4. test whether those features have predictive value,
5. explain results through robust backtests and factor attribution.

## Research hypothesis

Narrative changes in financial filings may contain useful information about future relative stock performance.

In particular, companies whose filings show rising uncertainty, margin pressure, liquidity risk, demand weakness, or litigation risk may underperform companies whose filings show improving management confidence, operational progress, and lower perceived risk.

A simplified testable formulation is:

```text
future_return_i,t+h = alpha + beta * narrative_score_i,t + controls_i,t + error_i,t
```

The project will evaluate this hypothesis over multiple horizons:

```text
20 trading days
60 trading days
120 trading days
```

## What the project demonstrates

This repository is designed to demonstrate skills at the intersection of LLM engineering, quantitative research, and production-oriented Python development.

Core components:

- SEC EDGAR ingestion
- filing metadata management
- HTML/text parsing
- financial section extraction
- long-document processing
- structured LLM extraction
- evidence-backed scoring
- Pydantic validation
- LLM output caching
- lexical sentiment baselines
- narrative factor engineering
- sector-neutral signal construction
- event-driven backtesting
- information coefficient analysis
- Fama-French factor regression
- anti-lookahead testing
- Streamlit dashboard

## Target architecture

```text
SEC EDGAR / price data / factor data
              |
              v
        ingestion layer
              |
              v
       parsing + section extraction
              |
              v
       chunking + embeddings
              |
              v
       LLM structured extraction
              |
              v
       feature store
              |
              v
       quant research engine
              |
              v
       dashboard + report
```

## Planned repository structure

```text
filings-to-alpha/
├── README.md
├── pyproject.toml
├── Makefile
├── docker-compose.yml
├── .env.example
├── requirements.txt
│
├── configs/
│   ├── universe.yaml
│   ├── llm.yaml
│   ├── backtest.yaml
│   └── data_sources.yaml
│
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── README.md
│
├── src/
│   └── filings_to_alpha/
│       ├── ingestion/
│       ├── parsing/
│       ├── llm/
│       ├── features/
│       ├── backtest/
│       ├── evaluation/
│       ├── api/
│       └── dashboard/
│
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_section_extraction.ipynb
│   ├── 03_signal_construction.ipynb
│   ├── 04_backtest.ipynb
│   └── 05_factor_attribution.ipynb
│
├── tests/
│   ├── test_sec_client.py
│   ├── test_section_extractor.py
│   ├── test_llm_schema.py
│   ├── test_no_lookahead.py
│   ├── test_portfolio.py
│   └── test_factor_regression.py
│
├── reports/
│   ├── methodology.md
│   ├── results.md
│   └── figures/
│
└── docs/
    ├── architecture.md
    ├── data_dictionary.md
    ├── llm_evaluation.md
    └── backtest_methodology.md
```

## MVP roadmap

### Milestone 1 — Data foundation

Build a clean SEC ingestion layer.

Deliverables:

- ticker to CIK mapping
- filing metadata table
- 10-K and 10-Q download pipeline
- local storage for raw filings
- first data audit notebook

### Milestone 2 — Parsing and section extraction

Extract useful filing sections.

Deliverables:

- HTML cleaning
- section detection
- MD&A extraction
- Risk Factors extraction
- parsing diagnostics

### Milestone 3 — Structured LLM extraction

Convert filing sections into structured narrative scores.

Deliverables:

- prompt templates
- Pydantic schemas
- JSON validation
- evidence extraction
- LLM cache
- failure handling

### Milestone 4 — Narrative feature engineering

Build quantitative signals from filing narratives.

Planned features:

- LLM risk score
- LLM improvement score
- narrative drift
- narrative surprise
- lexical sentiment baseline
- fundamental baseline

### Milestone 5 — Backtesting and attribution

Evaluate signals in a quant research framework.

Deliverables:

- event-driven backtest
- long/short decile portfolio
- sector-neutral ranking
- transaction cost assumptions
- information coefficient
- factor regression
- anti-lookahead tests

### Milestone 6 — Dashboard and report

Turn the project into a portfolio-quality research system.

Deliverables:

- Streamlit dashboard
- methodology report
- results report
- architecture documentation
- README screenshots

## Expected commands

The final project should be reproducible through simple commands:

```bash
make setup
make ingest
make parse
make llm-extract
make features
make backtest
make dashboard
make test
```

## Anti-lookahead principles

The backtest will enforce strict data availability rules:

- no future filings can be used to score past observations
- no future prices can enter feature construction
- trades can only be simulated after the filing date
- fundamental data must be aligned with its publication date
- all signal dates must be auditable

## Evaluation philosophy

The project does not assume that LLM-based narrative signals will produce spectacular alpha.

A credible result may show modest predictive power, sector-specific effects, weak performance after costs, or no standalone alpha.

The purpose is to demonstrate a rigorous research workflow:

- clear hypothesis
- reproducible data pipeline
- auditable LLM outputs
- robust baselines
- honest backtesting
- factor-aware evaluation

## Disclaimer

This project is for research and educational purposes only.

It does not provide investment advice, trading recommendations, or financial recommendations.

