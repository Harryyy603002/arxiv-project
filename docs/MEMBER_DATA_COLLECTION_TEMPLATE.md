# TEAM MEMBER DATA COLLECTION TEMPLATE (POSTER & DEFENSE SYNTHESIS)
**Project**: End-to-End Hierarchical Parsing and High-Precision Entity Resolution on 20,000 arXiv Publications
**Target**: Data Collection Form for Member AI Assistants (Quoc, Nguyen, Khai, Tri)
**Instructions for Member AI**:
1. Run the inspection script snippets provided below on your local machine / workspace.
2. Fill in the `[TO-FILL]` fields in Section 2 with your actual measured numbers.
3. Keep exact figures (do not fabricate or approximate). If a metric does not apply to your role, write `N/A`.
4. Send the completed markdown text back to the integration lead to synthesize into the final poster and group defense dossier.

---

## 1. Automated Metric Extraction Scripts

Run these commands in PowerShell in your repository root to extract your exact metrics:

```powershell
# 1. Milestone 1 Crawl & Storage Stats
python -c "
import json, glob, os
bm = glob.glob('data/benchmark_m1*.json')
if bm:
    d = json.load(open(bm[0], encoding='utf-8'))
    print('M1 Crawl Time (s):', d.get('total_duration', 'N/A'))
    print('Rate Limit Wait (s):', d.get('total_wait_time', 'N/A'))
papers = glob.glob('data/*-*/paper.json')
print('Total Crawled Papers:', len(papers))
"

# 2. Milestone 2 Parsing & Deduplication Stats
python -c "
import json, glob
stats_file = 'data/m2_stats.json'
if glob.glob(stats_file):
    d = json.load(open(stats_file, encoding='utf-8'))
    print('M2 Papers Parsed:', len(d))
    bib_count = sum(len(v.get('bib_entries', [])) for v in d.values() if isinstance(v, dict))
    print('Total Canonical BibTeX Entries:', bib_count)
"

# 3. Milestone 3 Labeling & Feature Stats
python -c "
import json, glob
labels = glob.glob('data/m3/labels/*.json')
manual = glob.glob('data/m3/labels/manual_*.json')
auto = glob.glob('data/m3/labels/auto_*.json')
print(f'Total Label Files: {len(labels)} (Manual: {len(manual)}, Auto: {len(auto)})')
n_pos = 0
tiers = {}
for f in labels:
    data = json.load(open(f, encoding='utf-8'))
    for k, v in data.items():
        if v.get('matched_ref_id'):
            n_pos += 1
            t = v.get('evidence_tier', 'unknown')
            tiers[t] = tiers.get(t, 0) + 1
print('Total Positives:', n_pos)
print('Tiers breakdown:', tiers)
"
```

---

## 2. Member Return Form (Fill and Send Back)

### A. Contributor Identity
* **Member Name**: [TO-FILL: Member full name]
* **Assigned Role**: [TO-FILL: e.g. P1 Crawl & Gather / P2 S2 & Auto-Label / P3 Discovery & Layout / P4 Model & Export]
* **Paper ID Range Assigned**: [TO-FILL: e.g. 2301.00001 to 2301.05000 (5,000 papers)]
* **Bundle Archive Name & Size**: [TO-FILL: e.g. bundle_<Name>.zip, XX MB]

---

### B. Milestone 1 - Crawling & Data Acquisition
* **Assigned Papers**: [TO-FILL: Total assigned count, e.g. 5,000]
* **Successfully Crawled Papers**: [TO-FILL: Number of papers with paper.json]
* **Paper Completion Rate**: [TO-FILL: %]
* **Total Historical Versions Crawled**: [TO-FILL: Total v1, v2... count]
* **Version Coverage Rate**: [TO-FILL: %]
* **Crawl Duration & Efficiency**:
  * Total crawl wall-clock time: [TO-FILL: hours or seconds]
  * Time spent in mandatory politeness sleep ($\ge 3.0$ s): [TO-FILL: hours / % of total time]
  * Rate-limit errors encountered (HTTP 429/503): [TO-FILL: count, resolution status]
* **Storage Optimization**:
  * Raw downloaded archive volume (with figures/media): [TO-FILL: GB]
  * Cleaned source archive volume (post-figure stripping): [TO-FILL: MB]
  * Storage compression ratio: [TO-FILL: X:1 ratio]
* **External Reference Fetching (Semantic Scholar)**:
  * Papers with valid S2 reference graphs: [TO-FILL: paper count]
  * Total external reference candidates fetched: [TO-FILL: total reference count]
  * S2 API 404 / unindexed papers: [TO-FILL: count]

---

### C. Milestone 2 - Hierarchical Parsing & Deduplication
* **Multi-File LaTeX Parsing**:
  * Papers successfully parsed to 5-level AST: [TO-FILL: count]
  * Percentage of papers requiring multi-file recursive resolution (`\input`/`\include`): [TO-FILL: %]
  * Maximum document inclusion depth observed: [TO-FILL: levels]
* **Bibliography Heterogeneity**:
  * Percentage of papers using standard `.bib` files: [TO-FILL: %]
  * Percentage of papers relying purely on inline `\bibitem` strings: [TO-FILL: %]
  * Total canonical BibTeX entries extracted: [TO-FILL: count]
* **Cross-Version Deduplication**:
  * Total raw bibliography entries before deduplication: [TO-FILL: count]
  * Deduplicated canonical entries: [TO-FILL: count]
  * Duplicate bibliography pruning percentage: [TO-FILL: % pruned / duplicate count]
  * Body text citation keys remapped without loss: [TO-FILL: % or status]
  * Total structural AST elements (`elements.json`): [TO-FILL: count]

---

### D. Milestone 3 - Entity Resolution & Machine Learning
* **Candidate Space & Pruning Gate**:
  * Raw Cartesian pairs before pruning ($m \times n$): [TO-FILL: count]
  * Candidate pairs retained after $\theta \ge 0.35$ title similarity gate: [TO-FILL: count]
  * Candidate space reduction percentage: [TO-FILL: % pruned]
  * Ground-truth recall retained post-pruning: [TO-FILL: %]
* **Weak Supervision & Evidence Breakdown**:
  * Total auto-labeled positive pairs: [TO-FILL: count]
  * Breakdown by evidence tier:
    - Tier 1 (`eprint` exact match): [TO-FILL: count / %]
    - Tier 2 (`doi` exact match): [TO-FILL: count / %]
    - Tier 3 (exact title match): [TO-FILL: count / %]
    - Tier 4 (fuzzy title match $\ge 0.85$): [TO-FILL: count / %]
  * Percentage backed by immutable persistent keys (`eprint` + `doi`): [TO-FILL: %]
* **Manual Gold Standard Benchmark**:
  * Number of manually curated publications: [TO-FILL: count, e.g. 5 papers]
  * Total verified positive citation-reference pairs: [TO-FILL: count]
  * Manual inspection yield rate (positives found per paper): [TO-FILL: % or hit rate]
* **Model Training & Evaluation (For P4 / Orchestrator)**:
  * Algorithm selected: [TO-FILL: e.g. LightGBM LambdaMART Ranker / GBDT]
  * Hyperparameters: [TO-FILL: objective, metric, lr, estimators]
  * Overall $\text{MRR@5}_{\text{manual}}$ (Gold standard holdout): [TO-FILL: score]
  * Overall $\text{MRR@5}_{\text{auto}}$ (Weak supervision holdout): [TO-FILL: score]
  * Top 5 most important features by model split/gain:
    1. [TO-FILL: feature 1]
    2. [TO-FILL: feature 2]
    3. [TO-FILL: feature 3]
    4. [TO-FILL: feature 4]
    5. [TO-FILL: feature 5]

---

### E. Real-World Engineering Friction & Discovered Insights
*Please describe 1-2 notable technical anomalies or bugs encountered in your slice and how your implementation handled them:*

1. **Anomaly 1**:
   - *Symptom/Incident*: [TO-FILL: Description of issue]
   - *Root Cause*: [TO-FILL: Technical cause]
   - *Resolution*: [TO-FILL: Implementation fix]

2. **Anomaly 2**:
   - *Symptom/Incident*: [TO-FILL: Description of issue]
   - *Root Cause*: [TO-FILL: Technical cause]
   - *Resolution*: [TO-FILL: Implementation fix]

---

### F. Parquet Export Verification (For P4 / Packaging)
* **Table Rows and Uncompressed / Parquet Sizes**:
  * `papers.parquet`: [TO-FILL: rows | MB]
  * `references.parquet`: [TO-FILL: rows | MB]
  * `elements.parquet`: [TO-FILL: rows | MB]
  * `hierarchy.parquet`: [TO-FILL: rows | MB]
  * `bibtex.parquet`: [TO-FILL: rows | MB]
  * `predictions.parquet`: [TO-FILL: rows | MB]
* **Hugging Face Hub Repository URL**: [TO-FILL: repository URL]
