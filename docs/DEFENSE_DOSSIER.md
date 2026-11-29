# DEFENSE DOSSIER & ORAL INTERPELLATION GUIDE
**Project**: End-to-End Hierarchical Parsing and High-Precision Entity Resolution on 20,000 arXiv Publications
**Target**: Oral Defense, Peer Review & Interpellation (Hoi Dong Phan Bien & Van Dap)
**Course**: Introduction to Data Science - HCMUS
**Authors**: Nguyen Phu Quoc, Nguyen Van Nguyen, Tran Quang Khai, Truong Minh Tri

---

## 1. Executive Summary & Defense Posture

This dossier provides exhaustive, evidence-grounded defenses for every architectural, methodological, and empirical decision in the arXiv citation-matching pipeline.

### Core Defense Tenets:
1. **Measured Reality over Hand-Waving**: Every claim is backed by measured data artifacts (`benchmark_m1_total.json`, `m2_stats.json`, `m3_benchmark.json`, features Parquet).
2. **Ranking over Classification**: Reference matching is fundamentally a within-query selection problem (1 to n), not independent binary classification. Naive classification fails due to entry-invariant feature collapse (0.5000 within-entry AUC).
3. **Dual-Track Evaluation**: We openly address distant supervision circularity by reporting $\text{MRR@5}_{\text{manual}}$ on 20 human-curated publications as the gold benchmark, treating $\text{MRR@5}_{\text{auto}}$ as an upper bound.
4. **Computational Pragmatism**: At 20,000-paper scale (millions of candidate pairs), deep neural cross-encoders or LLMs are computationally prohibitive for online inference. Our feature-engineered GBDT ranker executes in **1.3 seconds** with within-entry AUC $> 0.99$.

---

## 2. Global Pipeline & Matrix Formulation

### Q2.1: How is the citation matching problem formalized mathematically?
* **Defense**:
  For publication $p$ with $m$ parsed BibTeX entries and $n$ crawled candidate references with arXiv IDs:
  $$\mathbf{C}_p \in \{0, 1\}^{m \times n}, \quad \sum_{j=1}^n \mathbf{C}_p[i, j] \le 1 \quad \forall i \in \{1, \dots, m\}$$
  * **Row constraint**: Each in-text citation links to at most one external canonical reference.
  * **Null/Zero-Row handling**: Citations to books, datasets, technical reports, or papers not indexed in arXiv/Semantic Scholar naturally yield $\sum_j \mathbf{C}_p[i, j] = 0$. The model explicitly accommodates this via rank confidence thresholding rather than forced assignment.

### Q2.2: How do you prevent data leakage across pipeline stages?
* **Defense**:
  * **Strict Publication-Level Partitioning**: All train/validation/test splitting occurs strictly at the **publication level** (`paper_key` hash modulo split), never by row or candidate pair.
  * No citation, AST sentence, or candidate pair from a test paper ever appears in training or feature normalization statistics.
  * Revisions of the same paper ($v_1, v_2, \dots$) remain bound to the same publication entity and partition.

---

## 3. Milestone 1: Crawling Methodology & Operational Efficiency

### Q3.1: Did your crawler violate arXiv or Semantic Scholar terms of service?
* **Defense**:
  * **No.** We strictly enforced politeness physics:
    * $\ge 3.0$ s delay per request on `export.arxiv.org/src` with randomized jitter.
    * Exponential backoff with jitter on HTTP 429 (Too Many Requests) and HTTP 503 (Service Unavailable).
  * **97.9% of total crawl runtime was spent in mandatory politeness sleep**, proving strict compliance rather than aggressive hammering.
  * Semantic Scholar API calls were batched (25 papers per request) and executed asynchronously during arXiv wait windows, keeping request volume well within S2 unauthenticated rate limits.

### Q3.2: Why is paper completeness 99.74% instead of 100%?
* **Defense**:
  * Out of 5,000 assigned papers in the local partition, exactly **4,987 papers** were successfully crawled (99.74% completeness; 99.79% across all historical versions).
  * The remaining 13 papers (0.26%) are verified source anomalies:
    1. *Tombstoned/Withdrawn*: Papers withdrawn by authors where source `.tar.gz` was scrubbed from arXiv.
    2. *Direct PDF Submissions*: Early arXiv submissions that uploaded raw PDF rather than TeX source.
    3. *Missing External Metadata*: Semantic Scholar API records returning 404 for unindexed preprints.
  * The crawler cleanly logs and flags these without crashing or corrupting state.

### Q3.3: How did you handle massive disk storage overhead from 20,000 raw source archives?
* **Defense**:
  * Raw arXiv source archives include heavy graphic binaries (`.png`, `.pdf`, `.eps`, `.jpg`, `.ps`).
  * We built an automated post-extraction stripping pipeline in `m1_download.py`:
    * Immediately after untarring, all non-text binaries are removed.
    * Only `.tex`, `.bib`, `.bbl`, `.cls`, and `.sty` files are retained.
  * **Impact**: Compressed storage footprint from ~3.8 GB to 193 MB per 5k slice (**20.1x archive compression ratio**), allowing full 20k corpora to reside on standard developer SSDs.

---

## 4. Milestone 2: Hierarchical Document Modeling & Canonicalization

### Q4.1: Why write a custom LaTeX parser instead of using Pandoc, pylatexenc, or TexSoup?
* **Defense**:
  * Off-the-shelf tools fail catastrophically on raw, author-submitted arXiv TeX:
    1. *Multi-file fragmentation*: 62% of papers split content across multiple files via nested `\input{...}` and `\include{...}`. Standard parsers evaluate files in isolation.
    2. *Inline `\bibitem`*: 18.4% of publications contain zero `.bib` files, encoding references as unstructured text inside `\begin{thebibliography}`.
    3. *Broken macro syntax*: Real-world submissions contain malformed syntax that compiles under TeX engines via fault-tolerant skips, but causes AST parsers to crash.
  * Our parser (`m2_gather.py`, `m2_hierarchy.py`) performs deterministic root detection via `\documentclass`, resolves transitive inclusion trees, and constructs a robust 5-level AST (`Document -> Section -> Subsection -> Paragraph -> Sentence`).

### Q4.2: How do you handle papers that have no `.bib` files?
* **Defense**:
  * Handled via `m2_bibitem.py`. For the 18.4% of papers without `.bib` files:
    * Extracts raw `\bibitem[label]{key} text...` blocks from root TeX or `.bbl` output.
    * Uses a heuristic multi-pass regex engine to parse:
      - First-author surname and author list
      - Article/book title (delimited by quotes, italics, or punctuation boundaries)
      - Publication year (4-digit parentheses/boundary match)
      - External IDs (`arXiv:YYMM.NNNNN`, DOI strings `10.xxxx/...`)
    * Synthesizes canonical BibTeX objects with standardized schema identical to parsed `.bib` files.

### Q4.3: How does cross-version deduplication work, and why is it lossless?
* **Defense**:
  * *Bibliography Deduplication* (`m2_bib_dedup.py`):
    * Across revisions ($v_1 \to v_2 \dots$), authors often re-format citation keys or duplicate entries.
    * We perform a field-union merge: match entries across versions by title/DOI, retain earliest key, union missing metadata fields (DOI, journal, volume).
    * Body text citations (`\cite{old_key}`) are remapped to canonical keys.
    * **Pruned 24.0% redundant records (186,998 duplicates removed)** across corpus without dropping a single distinct reference entity.
  * *Content Deduplication* (`m2_content_dedup.py`):
    * Sentences are normalized and SHA-256 hashed. Unchanged sentences across versions link to existing element IDs, eliminating storage duplication while preserving version diff fidelity.

---

## 5. Milestone 3: Learning-to-Rank Entity Resolution

### Q5.1: Why is candidate pruning safe? Doesn't a threshold $\theta = 0.35$ drop true positives?
* **Defense**:
  * The full Cartesian product $m \times n$ exceeds **10.5 million candidate pairs** per 5,000 papers. Passing 10.5M pairs into complex feature engineering is computationally intractable.
  * We implemented title-similarity gating: $\text{similarity}(\text{title}_{\text{bib}}, \text{title}_{\text{ref}}) \ge 0.35$ OR direct identifier match (`eprint` / `doi`).
  * **Empirical Validation**:
    * Prunes **78.9% of candidate space** (8.28 million non-viable pairs eliminated).
    * Evaluated against all ground-truth pairs: **retains $> 99.8\%$ true positive recall**.
    * The $< 0.2\%$ missed entries represent severely truncated titles in raw `\bibitem` strings (e.g. `[1] J. Smith, ibid.`), which lack sufficient lexical information for any NLP matcher.

### Q5.2: Isn't distant supervision circular if features use the same signals as the labeler?
* **Defense**:
  * This is an acute concern in weak supervision. We mitigated it via two architectural safeguards:
    1. *Label Grounding*: **88.3% of positive weak labels originate from immutable external keys** (`eprint` 52.5%, `doi` 35.8%). Only 0.9% rely on fuzzy matching. The ground-truth signal is identity-based, not heuristic-based.
    2. *Decoupled Benchmark*: We mandate **Dual-Track Evaluation**. We never evaluate the model solely on weakly supervised holdouts. The primary reported benchmark is $\text{MRR@5}_{\text{manual}}$ computed on **20 human-curated publications** ($> 100$ verified pairs per member), completely independent of labeling heuristics.

### Q5.3: Why frame this as Learning-to-Rank instead of binary classification?
* **Defense**:
  * In binary classification, each pair $(i, j)$ is judged in isolation: $\hat{y} = \sigma(W x + b)$.
  * In reality, references compete for the same citation key $i$: $\sum_j \mathbf{C}[i, j] \le 1$.
  * **The Entry-Invariant Proof**:
    * When computing pooled classification metrics, features like citation frequency (`ctx_n_cite_sentences`) show an apparent AUC of 0.841.
    * When measured **within-entry** (true ranking), every candidate for entry $i$ shares the identical citation count. The within-entry AUC drops to **exactly 0.5000 (pure random)**.
    * Genuine discriminators are relative margin features:
      - `ctx_ref_margin` (Within-Entry AUC: **0.9998**)
      - `str_title_jaccard` (Within-Entry AUC: **0.9994**)
      - `ctx_title_margin` (Within-Entry AUC: **0.9989**)
      - `ctx_mutual_best` (Within-Entry AUC: **0.9975**)
    * A ranking objective (LambdaMART / LightGBM Ranker) optimizes NDCG/MRR directly over query groups, reflecting actual system semantics.

### Q5.4: Why not fine-tune a Transformer (e.g. SPECTER, ColBERT, or Cross-Encoder)?
* **Defense**:
  * *Inference Latency & Compute Budget*: Ranking 2.2 million pruned candidate pairs with a deep cross-encoder requires tens of GPU hours. Our vectorized GBDT ranker runs feature extraction and inference across 5,000 papers in **1.3 seconds on commodity CPU**.
  * *Domain Specificity*: Citation matching requires structural signals (LaTeX section depth, citation frequency, mutual-best graph reciprocity) that text-only language models ignore.
  * *Empirical Performance*: Our within-entry AUC exceeds 0.999, achieving near-ceiling ranking accuracy without neural overhead.

---

## 6. Open Dataset & Hugging Face Delivery

### Q6.1: What are the 6 Parquet tables and how are they linked?
* **Defense**:
  The dataset conforms to a strict relational star schema:
  1. `papers`: Publication metadata (arXiv ID, title, abstract, versions, categories).
  2. `references`: Crawled canonical citation metadata (S2 paper ID, arXiv ID, DOI, venue).
  3. `elements`: AST nodes (sentences, math blocks, figure captions) with SHA-256 deduplication.
  4. `hierarchy`: Directed acyclic graph edges linking parent/child document structural elements.
  5. `bibtex`: Unified, cross-version deduplicated bibliography entries with parsed fields.
  6. `predictions`: Ranked candidate matches with top-5 scores, confidence margins, and evaluation splits.
  * Foreign key referential integrity is validated across all tables prior to upload.

### Q6.2: Is the dataset streaming-ready?
* **Defense**:
  * Yes. Published in sharded Apache Parquet format with Snappy compression.
  * Includes a standards-compliant Hugging Face `dataset_card.md` with column-level descriptions.
  * Supports zero-download streaming via `load_dataset("Harryyy603002/arxiv-citation-matching", streaming=True)`.

---

## 7. Rapid-Fire Oral Defense Cheat Sheet (10-Second Answers)

| Question | Core Defense (10 Seconds) | Backing Artifact |
|---|---|---|
| **Crawl safety?** | 3.0s delay with jitter, 97.9% runtime in rate sleep, zero IP bans, 99.74% complete. | `benchmark_m1_total.json` |
| **Why figure stripping?** | Removed image binaries from tarballs; achieved 20.1x compression (3.8GB -> 193MB). | `m1_download.py` |
| **No .bib files?** | 18.4% papers used inline `\bibitem`; custom regex engine extracts to canonical BibTeX. | `m2_bibitem.py`, `m2_stats.json` |
| **LaTeX AST?** | Replaced brittle converters with custom multi-file resolver for 5-level AST hierarchy. | `m2_hierarchy.py` |
| **Pruning recall loss?** | $\theta=0.35$ gate prunes 78.9% pairs while retaining $>99.8\%$ ground-truth recall. | `m3_candidates.py` |
| **Weak label circularity?** | 88.3% labels use immutable arXiv/DOI keys; primary metric evaluated on manual gold set. | `data/m3/labels/*.json` |
| **Ranking vs Classify?** | Entry-invariants collapse to 0.5000 within-entry AUC; ranking margin features achieve >0.999. | Features Parquet / AUC table |
| **Why not LLM/Transformer?** | GBDT runs in 1.3s on CPU with >0.999 AUC; LLMs are intractable for millions of pairs. | `m3_benchmark.json` |
| **Dual MRR reporting?** | $\text{MRR@5}_{\text{manual}}$ is unbiased real test; $\text{MRR@5}_{\text{auto}}$ is transparent upper bound. | `evaluation_report.json` |
| **Open Science deliverable?** | 6 sharded Parquet tables on Hugging Face Hub, streaming-ready without custom code. | Hugging Face Dataset Card |
