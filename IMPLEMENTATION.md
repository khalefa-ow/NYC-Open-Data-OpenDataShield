# Implementation plan

## MVP scope

Python, uv, DuckDB, Parquet, Pydantic, a conventional detector (e.g. Presidio), local LLM through a model adapter, pytest, and a small Streamlit dashboard. Add LangGraph only after the individual pipeline stages work. Exact versions and licenses will be pinned during implementation.

| Stage | Acceptance criteria |
|---|---|
| Synthetic benchmark | Seeded generator; fictional identities; separated ground truth; documented schema |
| Data profiler | CSV/Parquet with text fields; reproducible schema and version manifest |
| Defensive extraction | Rules, conventional detector, LLM and hybrid; evidence references validated |
| Defense library | Field suppression, generalization, evidence-guided redaction; deterministic policy checks |
| Evaluation | Separate privacy and utility metrics; conventional baseline; held-out synthetic test split |
| Optimizer | Greedy candidate search within limits; no release when constraints fail |
| Dashboard | Select approved synthetic experiment; compare measured results; export aggregate report |

## Interface sketch (not implemented)

- `ods benchmark generate --seed 42`
- `ods profile --dataset synthetic-v1`
- `ods extract --method hybrid --dataset synthetic-v1`
- `ods protect --policy configs/privacy.yaml --optimizer greedy`
- `ods evaluate --split test`

## Planned source layout

`src/opendatashield/{ingestion,extraction,risk,defense,optimizer,evaluation,policies}`; `benchmark/`; `configs/`; `dashboard/`; `tests/`; `experiments/`.

## Engineering guardrails

Use typed contracts and unit tests for each stage. Check evidence spans and dataset versions; do not trust model confidence as a calibrated probability. Keep models used for development distinct from held-out evaluation models. Treat source text as untrusted and restrict tools. Enforce policies independently from model recommendations. Store aggregate results and redacted traces; avoid logging sensitive source data. Cap model calls and cost. Require human approval for real releases.

Advanced spatial analysis, multi-release risk optimization, differential privacy and agent orchestration are extensions after the MVP, not prerequisites for the festival demonstration.
