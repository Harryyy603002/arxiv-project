# POSTER BLUEPRINT & PRESENTATION PLAN
**Project**: End-to-End Hierarchical Parsing & Entity Resolution on 20,000 arXiv Publications
**Target**: Portrait A2 Poster (420 x 594 mm)
**Context**: Final Showcase & Defense, Introduction to Data Science (HCMUS)

---

## 1. Poster Architecture & Visual Hierarchy (Portrait A2)

Visual flow follows reader gaze: top-down, left-to-right. Each Milestone represents a distinct technical discipline in the data science lifecycle.

```
+-----------------------------------------------------------------------------------+
|  HEADER (10%): Project Title, Team Members, Affiliation, Badges (Code, Dataset)   |
+-----------------------------------------------------------------------------------+
|  OVERVIEW BAND (12%): Problem Definition -> Matrix Formulation -> Pipeline Flow   |
+-------------------------+--------------------------------+------------------------+
| COLUMN 1 (30%): M1      | COLUMN 2 (35%): M2             | COLUMN 3 (35%): M3     |
| DATA ACQUISITION        | DOCUMENT MODELING              | ENTITY RESOLUTION      |
|                         |                                |                        |
| Topic: Crawling Method  | Topic: AST Hierarchy &         | Topic: Learning-to-    |
| & Operational Efficiency| Schema Canonicalization        | Rank & Open Benchmark  |
|                         |                                |                        |
| - Politeness Physics    | - Multi-File AST Resolver      | - Search Space Pruning |
| - Interleaved Concurrency| - Inline \bibitem Parsing    | - 4-Tier Weak Labels   |
| - 20.1x Storage Squeeze | - Cross-Version Field Union    | - 29 Multi-Modal Feats |
| - 99.74% Completeness   | - Lossless Deduplication       | - Within-Entry AUC     |
| - Fig: Crawl Waterfall  | - Fig: TeX AST & Dedup Flow    | - Dual MRR@5 & HF Hub  |
+-------------------------+--------------------------------+------------------------+
|  FOOTER (6%): Open Source Links, Dataset Card, Reproducibility Commands, QR Codes  |
+-----------------------------------------------------------------------------------+
```

---

## 2. Visual Assets & Figure Selection

Maximum 6 high-impact figures. Clean vector graphics, unified color palette, readable from 1.5 m distance.

| Asset | Column | Type | Description | Key Takeaway |
|---|---|---|---|---|
| **Fig 1** | Band 1 | Pipeline Flow | End-to-end data flow: arXiv/S2 -> LaTeX AST -> Deduplication -> Candidate Matrix -> Ranker -> Hugging Face | Unified multi-stage data science architecture |
| **Fig 2** | Col 1 (M1) | Runtime Waterfall | Crawl breakdown: 97.9% time in rate compliance, 99.74% paper completeness | High-throughput crawling under strict politeness rules |
| **Fig 3** | Col 2 (M2) | AST & Dedup Flow | Multi-file LaTeX tree expansion and 24.0% cross-version bibliography duplicate elimination | Transforming chaotic TeX into clean relational schema |
| **Fig 4** | Col 3 (M3) | Evidence Donut | Weak supervision label breakdown: eprint (52.5%), DOI (35.8%), exact title (10.8%), fuzzy title (0.9%) | 88.3% deterministic ground-truth labels |
| **Fig 5** | Col 3 (M3) | AUC Bar Chart | Within-entry ranking AUC across 29 features (highlighting the 0.5000 entry-invariant drop) | Methodological validity of ranking formulation |
| **Fig 6** | Col 3 (M3) | Relational Schema | 6-table streaming Parquet schema published on Hugging Face | Standards-compliant open dataset release |

---

## 3. Section Content - Specialized by Milestone Topic

### 3.1 Header & Overview Band
* **Title**: End-to-End Hierarchical Parsing and High-Precision Entity Resolution on 20,000 arXiv Publications
* **Subtitle**: Scalable Corpus Engineering, Context-Aware Reference Matching, and Sharded Streaming Parquet Dataset
* **Authors**: Nguyen Phu Quoc, Nguyen Van Nguyen, Tran Quang Khai, Truong Minh Tri
* **Institution**: Faculty of Computer Science, University of Science, VNU-HCM (HCMUS)
* **Problem Formalization**:
  * Unstructured citations in LaTeX documents (`\cite{key}`, `\bibitem`) lack persistent global identifiers.
  * Goal: Automatically link extracted bibliography entries to canonical external papers (arXiv IDs) crawled via Semantic Scholar API.
  * Matrix Formulation: For publication $p$ with $m$ parsed entries and $n$ candidate references:
    $$\mathbf{C}_p \in \{0, 1\}^{m \times n}, \quad \sum_{j=1}^n \mathbf{C}_p[i, j] \le 1$$
    Row constraint: Each citation links to at most one reference; unindexed citations (books, code) form valid all-zero rows.

---

### 3.2 Column 1: Milestone 1 - Crawling Methodology & Operational Efficiency
*Focus: How to design and operate a resilient, rate-compliant crawling pipeline that achieves near-perfect corpus completeness with minimal storage footprint.*

* **Politeness Physics & Rate Compliance**:
  * Strict request pacing: $\ge 3.0$ s delay per request to `export.arxiv.org/src` with randomized jitter to respect server infrastructure.
  * Adaptive fault tolerance: exponential backoff with jitter upon encountering HTTP 429 (Too Many Requests) or HTTP 503 (Service Unavailable).
* **Asynchronous Interleaved Concurrency**:
  * Semantic Scholar API batch requests (25 papers/batch) execute concurrently during mandatory arXiv wait intervals.
  * Overlaps high-latency external graph discovery with arXiv politeness cycles, hiding network overhead without exceeding rate boundaries.
* **Storage Optimization (Figure Stripping)**:
  * Raw source archives contain heavy embedded media (`.png`, `.pdf`, `.eps`, `.jpg`).
  * Immediate post-extraction filtering strips binary artifacts, compressing disk storage from ~3.8 GB to 193 MB per 5k slice (**20.1x archive compression ratio**).
* **Operational Resilience & Completeness Metrics**:
  * Write-ahead atomic state caching enables instant zero-loss resume after network dropouts.
  * **99.74% paper completeness** (4,987 / 5,000 in local slice; ~19,950 group-wide).
  * **99.79% version coverage** across all historical publication revisions.
  * **97.9% of total crawl time spent in mandatory politeness pacing**, verifying that the crawler operated at the theoretical speed limit imposed by arXiv.

---

### 3.3 Column 2: Milestone 2 - Hierarchical Document Modeling & Canonicalization
*Focus: How to transform heterogeneous, non-standardized LaTeX source trees into a structured, relational document hierarchy with lossless cross-version deduplication.*

* **Multi-File AST Tree Synthesis**:
  * Deterministic root detection: scans candidate files for `\documentclass` to identify compilation entry points.
  * Transitive inclusion resolver: recursively parses `\input{...}` and `\include{...}` statements to reconstruct unified document structure.
  * 5-level AST hierarchy mapping:
    $$\text{Document} \to \text{Section} \to \text{Subsection} \to \text{Paragraph} \to \text{Sentence / Math / Figure}$$
  * Preserves structural context: differentiates between running text, block mathematics, and figure captions for downstream feature extraction.
* **Bibliography Canonicalization & Inline `\bibitem` Extraction**:
  * Unstructured citations: **18.4% of publications lack dedicated `.bib` files**, relying entirely on free-form inline `\bibitem` blocks.
  * Specialized regex normalization engine extracts author names, titles, publication venues, years, and identifiers into a unified BibTeX schema.
* **Cross-Version Evolution & Lossless Deduplication**:
  * *Bibliography Deduplication*: Merges repeated entries across revisions via field union (earliest timestamp, richest metadata). Citation keys in document body automatically remapped to canonical IDs.
  * **Pruned 24.0% redundant bibliography records** (186,998 duplicate entries removed).
  * *Sentence-Level Content Hashing*: SHA-256 fingerprinting of normalized sentences tracks revision edits without storing duplicate content.
* **Relational Corpus Tables**:
  * Outputs standardized relational tables (`elements`, `hierarchy`, `bibtex`) ready for relational queries and candidate pair generation.

---

### 3.4 Column 3: Milestone 3 - Learning-to-Rank Entity Resolution & Benchmark Delivery
*Focus: How to formulate entity resolution as a learning-to-rank problem, construct high-precision distant supervision labels, and distribute an open streaming benchmark.*

* **Candidate Search Space Pruning**:
  * Full Cartesian matching $m \times n$ yields $> 10.5\text{M}$ candidate pairs per 5,000 papers.
  * Fast title-similarity gating ($\theta = 0.35$) eliminates **78.9% of non-viable pairs** (pruning 8.28M pairs) while preserving **$> 99.8\%$ ground-truth recall**.
* **Distant Supervision via 4-Tier Evidence Hierarchy**:
  * Resolves training label scarcity without manual annotation bottlenecks:
    $$\text{Tier 1: eprint Match} \succ \text{Tier 2: DOI Match} \succ \text{Tier 3: Exact Title} \succ \text{Tier 4: Fuzzy Title } (\ge 0.85)$$
  * **88.3% of positive labels derived from immutable external keys** (`eprint` 52.5%, `doi` 35.8%), ensuring clean training ground truth.
  * Hard negative mining: candidate pairs passing the pruning gate but failing tier verification provide challenging non-match examples.
* **Multi-Modal Feature Engineering & Within-Entry Discriminability**:
  * 29 engineered features: 11 string/identity similarities (`str_*`) and 18 contextual/hierarchy signals (`ctx_*`).
  * *Ranking vs Classification Discovery*: Global pooled classification correlation misleads (e.g. citation count AUC 0.841 drops to **0.5000 within-entry AUC**). Genuine discriminators are score margins (`ctx_ref_margin` **0.9998**, `str_title_jaccard` **0.9994**).
* **Dual-Track MRR@5 Evaluation**:
  * Publication-level zero-leakage split prevents cross-split contamination.
  * Primary benchmark: $\text{MRR@5}_{\text{manual}}$ evaluated on 20 human-curated publications ($> 100$ verified pairs/member).
  * Secondary upper-bound: $\text{MRR@5}_{\text{auto}}$ reported to transparently account for shared weak-supervision signals.
* **Deliverable - Sharded Streaming Parquet Hub**:
  * 6 public Parquet tables hosted on Hugging Face (`papers`, `references`, `elements`, `hierarchy`, `bibtex`, `predictions`).
  * Direct cloud streaming enabled without local disk requirements.

---

## 4. Interpellation Defense Summary

*(For the complete 173-line oral defense dossier, mathematical proofs, and 10-second rapid-fire responses, see [docs/DEFENSE_DOSSIER.md](./DEFENSE_DOSSIER.md))*

* **M1: Crawling Methodology & API Politeness**
  * *Challenge*: "Did you abuse arXiv and Semantic Scholar servers to crawl 20k papers?"
  * *Defense*: No. Strict $\ge 3.0$ s delays with backoff were enforced; 97.9% of crawl duration was spent in polite rate-compliance sleep. Interleaved pipelining hid S2 API latency during arXiv wait windows, achieving 99.74% completeness and 20.1x storage compression without triggering a single IP ban.

* **M2: Document Modeling & Heterogeneous TeX**
  * *Challenge*: "Why not use Pandoc or simple text scraping for LaTeX documents?"
  * *Defense*: Pandoc fails on multi-file `\input` inclusions, custom macros, and raw inline `\bibitem` blocks (present in 18.4% of papers). Our parser constructs an explicit 5-level AST hierarchy, normalizes free-form `\bibitem` strings into canonical BibTeX, and deduplicates 24.0% redundant entries across revisions with 100% key-relink integrity.

* **M3: Entity Resolution & Evaluation Integrity**
  * *Challenge*: "Why use Learning-to-Rank over LLMs, and isn't distant supervision circular?"
  * *Defense*: Cross-encoders and LLMs are computationally prohibitive for millions of candidate pairs at inference time; our feature-engineered ranker runs in 1.3 s with within-entry AUC $> 0.99$. Distant supervision is 88.3% anchored on immutable keys (`eprint`, `doi`), and our primary evaluation metric ($\text{MRR@5}_{\text{manual}}$) is calculated strictly on human-labeled gold papers, eliminating circularity.

---

## 5. Member Synthesis Workflow

To populate final figures and numbers across the 20,000-paper corpus from all 4 members:
1. Dispatch [docs/MEMBER_DATA_COLLECTION_TEMPLATE.md](./MEMBER_DATA_COLLECTION_TEMPLATE.md) to each member's AI assistant.
2. Member AIs run the embedded PowerShell/Python inspection commands on their slice.
3. Member AIs return their completed Section 2 return forms.
4. Integrate returned metrics into Figures 1-6 and column reality strips.

