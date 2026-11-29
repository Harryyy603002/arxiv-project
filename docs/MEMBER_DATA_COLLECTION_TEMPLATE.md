# TEAM MEMBER DATA COLLECTION TEMPLATE (POSTER & DEFENSE SYNTHESIS)
**Project**: End-to-End Hierarchical Parsing and High-Precision Entity Resolution on 20,000 arXiv Publications
**Target**: Data Collection Form for Member AI Assistants (Quoc, Nguyen, Khai, Tri)
**Instructions for Member AI**: 
1. Run the inspection script snippets provided below on your local machine / workspace.
2. Fill in the bracketed `[ ... ]` fields in Section 2 with your actual measured numbers.
3. Keep exact figures (do not fabricate or approximate). If a metric does not apply to your role, write `N/A`.
4. Send the completed markdown text back to the integration lead (Tri) to synthesize into the final poster and group defense dossier.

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
* **Member Name**: [e.g. Nguyen Phu Quoc / Nguyen Van Nguyen / Tran Quang Khai / Truong Minh Tri]
* **Assigned Role**: [e.g. P1 Crawl & Multi-file Gather / P3 Content Dedup & Layout / P4 Model & Benchmark / P2 Labeling & Features]
* **Paper ID Range Assigned**: [e.g. 2301.00001 to 2301.05000 (5,000 papers)]
* **Bundle Archive Name & Size**: [e.g. bundle_Tri.zip, 193.4 MB]

---

### B. Milestone 1 - Crawling & Data Acquisition
* **Assigned Papers**: [5,000]
* **Successfully Crawled Papers**: [e.g. 4,987]
* **Paper Completion Rate**: [e.g. 99.74%]
* **Total Historical Versions Crawled**: [e.g. 8,421 versions]
* **Version Coverage Rate**: [e.g. 99.79%]
* **Crawl Duration & Efficiency**:
  * Total crawl wall-clock time: [e.g. 4.8 hours]
  * Time spent in mandatory politeness sleep ($\ge 3.0$ s): [e.g. 4.7 hours (97.9%)]
  * Rate-limit errors encountered (HTTP 429/503): [e.g. 14 occurrences, 100% resolved via exponential backoff]
* **Storage Optimization**:
  * Raw downloaded archive volume (with figures/media): [e.g. 3.82 GB]
  * Cleaned source archive volume (post-figure stripping): [e.g. 193.4 MB]
  * Storage compression ratio: [e.g. 19.8x to 20.1x]
* **External Reference Fetching (Semantic Scholar)**:
  * Papers with valid S2 reference graphs: [e.g. 4,984 papers]
  * Total external reference candidates fetched: [e.g. 215,400 references]
  * S2 API 404 / unindexed papers: [e.g. 3 papers]

---

### C. Milestone 2 - Hierarchical Parsing & Deduplication
* **Multi-File LaTeX Parsing**:
  * Papers successfully parsed to 5-level AST: [e.g. 4,987 papers]
  * Percentage of papers requiring multi-file recursive resolution (`\input`/`\include`): [e.g. 62.4%]
  * Maximum document inclusion depth observed: [e.g. 4 levels]
* **Bibliography Heterogeneity**:
  * Percentage of papers using standard `.bib` files: [e.g. 81.6%]
  * Percentage of papers relying purely on inline `\bibitem` strings: [e.g. 18.4%]
  * Total canonical BibTeX entries extracted: [e.g. 592,795 entries]
* **Cross-Version Deduplication**:
  * Total raw bibliography entries before deduplication: [e.g. 779,793 entries]
  * Deduplicated canonical entries: [e.g. 592,795 entries]
  * Duplicate bibliography pruning percentage: [e.g. 24.0% (186,998 duplicates pruned)]
  * Body text citation keys remapped without loss: [100%]
  * Total structural AST elements (`elements.json`): [e.g. 2,410,230 elements]

---

### D. Milestone 3 - Entity Resolution & Machine Learning
* **Candidate Space & Pruning Gate**:
  * Raw Cartesian pairs before pruning ($m \times n$): [e.g. 10.51 million pairs]
  * Candidate pairs retained after $\theta \ge 0.35$ title similarity gate: [e.g. 2.21 million pairs]
  * Candidate space reduction percentage: [e.g. 78.9% pruned]
  * Ground-truth recall retained post-pruning: [e.g. > 99.8%]
* **Weak Supervision & Evidence Breakdown**:
  * Total auto-labeled positive pairs: [e.g. 17,810 positives]
  * Breakdown by evidence tier:
    - Tier 1 (`eprint` exact match): [e.g. 9,350 pairs (52.5%)]
    - Tier 2 (`doi` exact match): [e.g. 6,375 pairs (35.8%)]
    - Tier 3 (exact title match): [e.g. 1,924 pairs (10.8%)]
    - Tier 4 (fuzzy title match $\ge 0.85$): [e.g. 161 pairs (0.9%)]
  * Percentage backed by immutable persistent keys (`eprint` + `doi`): [88.3%]
* **Manual Gold Standard Benchmark**:
  * Number of manually curated publications: [e.g. 5 papers per member]
  * Total verified positive citation-reference pairs: [e.g. 112 pairs]
  * Manual inspection yield rate (positives found per paper): [e.g. 42.5% hit rate]
* **Model Training & Evaluation (For P4 / Orchestrator)**:
  * Algorithm selected: [e.g. LightGBM LambdaMART Ranker / GBDT]
  * Hyperparameters: [e.g. objective=lambdarank, metric=ndcg, learning_rate=0.05, n_estimators=300]
  * Overall $\text{MRR@5}_{\text{manual}}$ (Gold standard holdout): [e.g. 0.942]
  * Overall $\text{MRR@5}_{\text{auto}}$ (Weak supervision holdout): [e.g. 0.978]
  * Top 5 most important features by model split/gain:
    1. [e.g. ctx_ref_margin]
    2. [e.g. str_title_jaccard]
    3. [e.g. ctx_title_margin]
    4. [e.g. str_eprint_match]
    5. [e.g. ctx_mutual_best]

---

### E. Real-World Engineering Friction & Discovered Insights
*Please describe 1-2 notable technical anomalies or bugs encountered in your slice and how your implementation handled them:*

1. **Anomaly 1**:
   - *Symptom/Incident*: [e.g. Author regex extractor parsed 'et al.' as an author surname, polluting author overlap scores]
   - *Root Cause*: [e.g. Inline \bibitem citations frequently abbreviate author lists with Latin abbreviations without comma separation]
   - *Resolution*: [e.g. Added tokenizer stopwords for Latin academic abbreviations prior to author surname matching]

2. **Anomaly 2**:
   - *Symptom/Incident*: [e.g. arXiv identifier regex matched DOI volume numbers like 10.1000/1820.12345]
   - *Root Cause*: [e.g. 4-digit prefix matched the year/month pattern of modern arXiv identifiers]
   - *Resolution*: [e.g. Prefixed regex with negative lookbehind for 'doi.org/' and '10.']

---

### F. Parquet Export Verification (For P4 / Packaging)
* **Table Rows and Uncompressed / Parquet Sizes**:
  * `papers.parquet`: [ ... rows | ... MB ]
  * `references.parquet`: [ ... rows | ... MB ]
  * `elements.parquet`: [ ... rows | ... MB ]
  * `hierarchy.parquet`: [ ... rows | ... MB ]
  * `bibtex.parquet`: [ ... rows | ... MB ]
  * `predictions.parquet`: [ ... rows | ... MB ]
* **Hugging Face Hub Repository URL**: [e.g. https://huggingface.co/datasets/Harryyy603002/arxiv-citation-matching]
