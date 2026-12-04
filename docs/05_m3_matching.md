# Milestone 3 — Citation Matching

M3 ranks arXiv references for BibTeX entries extracted during M2. Its inputs are
the candidate pairs from `candidates.json`, M1 reference metadata, and the M2
paper content used for citation context.

## Pipeline stages

Run stages through `src/run_m3.py` from the repository root:

```powershell
python src/run_m3.py --data-dir ./data --stage pick --member 3
python src/run_m3.py --data-dir ./data --stage label --member 3 --split-only
python src/run_m3.py --data-dir ./data --stage features --member 3 --split-only
python src/run_m3.py --data-dir ./data --stage train,predict,evaluate
python src/run_m3.py --data-dir ./data --stage publish --member 3
```

The available stages are `pick`, `label`, `features`, `train`, `predict`,
`evaluate`, `publish`, and `all`. Use `--help` for supported options. The
[M3 runbook](./M3_RUNBOOK.md) describes the team workflow, manual labeling, and
bundle exchange.

1. **Pick** creates or updates `m3/split.json` for a member.
2. **Label** writes manual and rule-based automatic labels under
   `m3/labels/`.
3. **Features** combines string-match and citation-context features for each
   candidate pair.
4. **Train** fits a ranking model and writes `m3/scores.parquet`.
5. **Predict** produces top-five candidate references.
6. **Evaluate** reports MRR@5 for the selected data partitions.
7. **Publish** exports the member's Parquet shards to Hugging Face.

## Labels and evaluation

Labels are stored per paper in `m3/labels/<paper_key>.json`; the member split
and train/validation/test assignment are stored in `m3/split.json`. Positive
labels identify the correct arXiv reference, while `null` records a reviewed
entry with no matching arXiv reference.

Automatic labels are generated from identity and metadata evidence such as
arXiv IDs, DOI, title, and author information. Since some of that evidence is
also used by the model, results on automatically labeled examples can be
optimistic. Report manual-label and auto-label evaluation results separately.

The [top-level README](../README.md) documents the current data formats and
feature groups.
