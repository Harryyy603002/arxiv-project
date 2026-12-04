# Project Overview

## What this project is

You are building a **citation-matching dataset** from a range of arXiv papers assigned by your instructor. The end product is a public Hugging Face dataset with six Parquet tables and a Jupyter Book report.

The pipeline runs in three milestones:

| Milestone | What you do | Key output |
| ----------- | ------------- | ------------ |
| **M1 — Crawling** | Discover, download, and collect reference metadata | `papers`, `references` tables |
| **M2 — Parsing** | Parse LaTeX into a hierarchy, standardize, deduplicate | `elements`, `hierarchy`, `bibtex` tables |
| **M3 — Matching** | Label, engineer features, train a model, evaluate | `predictions` table |

Each milestone builds on the previous one. M2 reads M1's `.tex`/`.bib` files and `refs.json`. M3 reads M2's `bibtex_merged.json` and `candidates.json` from M2.

---

## Schedule (from team planning PDF)

| Day | Date | Milestone target |
| ----- | ------ | ----------------- |
| 1 | 19/10/2026 | Kick-off, environment setup |
| 6 | 24/10/2026 | **M1 complete** |
| 12 | 30/10/2026 | **M2 complete** |
| 18 | 05/11/2026 | **M3 + poster complete** |
| — | 06/11/2026 | Formal submission |

Work intentionally overlaps: M2 can start parsing papers as soon as M1 produces `.tex` files for the first batch. M3 labeling can start as soon as M2 produces `candidates.json` for a few papers.

---

## Team ownership

| Person | M1 role | M2 role | M3 role |
| -------- | --------- | --------- | --------- |
| **P1** | Source download (`m1_download.py`) | Multi-file gather + hierarchy (`m2_gather.py`, `m2_hierarchy.py`) | — |
| **P2** | Semantic Scholar references (`m1_references.py`) | — | Auto-labeler (`m3_auto_labeler.py`) |
| **P3** | Metadata + version discovery (`run_m1.py`: `read_ids`, `discover`) | Cleanup, sentence splitting, content dedup (`m2_cleanup.py`, `m2_sentences.py`, `m2_content_dedup.py`) | — |
| **P4** | Benchmarking + run script (`utils/benchmark.py`, `crawler/m1_aggregate.py`, `crawler/m1_tables.py`) | BibTeX dedup + export (`m2_bib_dedup.py`, `utils/schemas.py`), schemas | Pipeline orchestration (`run_m3.py`), predictions, evaluation |

Buddy review pairs: **P1 ↔ P3** and **P2 ↔ P4**.

---

## Deliverables

1. **Code repository** — `github.com/Harryyy603002/arxiv-project`, cumulative commits per milestone.
2. **Jupyter Book** — hosted on GitHub Pages, one section per milestone, figures generated at build time.
3. **Hugging Face dataset** — sharded Parquet, six tables (`papers`, `references`, `elements`, `hierarchy`, `bibtex`, `predictions`).
4. **A2 portrait poster** — submitted as `.pptx`, presented at poster session.

---

## Current implementation

The current pipeline entry points are `src/run_m1.py`, `src/run_m2.py`, and
`src/run_m3.py`. For current run commands and implementation status, use the
[repository README](../README.md) and the [M3 guide](./05_m3_matching.md).
The schedule and ownership tables above describe the original project plan.

---

## How to read these docs

Start with the [repository README](../README.md).

- **[01_system_architecture.md](01_system_architecture.md)** — file structure and data flow diagram
- **[02_data_contracts.md](02_data_contracts.md)** — exact JSON/Parquet schemas for every file
- **[03_m1_crawling.md](03_m1_crawling.md)** — M1 functions, run commands, issues
- **[04_m2_parsing.md](04_m2_parsing.md)** — M2 functions, run commands, issues
- **[05_m3_matching.md](05_m3_matching.md)** — current M3 pipeline
- **[06_integration.md](06_integration.md)** — how milestones hand off data to each other
- **[07_testing_and_performance.md](07_testing_and_performance.md)** — tests, benchmarks, known bugs
- **[08_development_log.md](08_development_log.md)** — decisions and history
