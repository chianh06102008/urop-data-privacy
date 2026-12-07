# tool — pre-release privacy check (planned)

Not started. This folder will hold a Python package, `privacy_audit/`, with tests in `tests/`.
Each module comes from one exercise, rewritten from the notebook code and tested against that exercise's results.

| Milestone | Module(s) | From | Done when |
|---|---|---|---|
| 1 | `generalize.py`, `attacks.py`, `utility.py` | Week 1 | Tests reproduce `week-01-linkage-attacks/results/attack_results.csv` and `utility_results.csv` |
| 2 | `metrics.py` (k, ℓ, t), `clean.py` (deduplication) | Week 2 | Tests reproduce the release A–D comparison table from Week 2 |
| 3 | Command line or Streamlit front end | — | Someone else can load a CSV, pick a setting and get the report and trade-off chart with one command |
