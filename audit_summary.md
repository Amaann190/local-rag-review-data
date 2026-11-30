# Blind audit summary — Stage-2 eligibility and Local-RAG extraction

## Prompt A — Stage-2 eligibility/facets

**Data and protocol**
- Stage-2 file: `eligibility_final.csv` — **2,362 rows**.
- Actual A columns: `eligible`, `facets` (mapped to `screener_A_eligible`, `screener_A_facets`).
- Titles/abstracts joined from `screening_input.csv`; 0 unmatched IDs.
- Sample: `df.sample(n=25, random_state=42)`; **0 missing abstracts**.
- **Blind labeling completed — screener_A columns were hidden during judgment.**

**Eligibility**

| | A yes | A no |
|---|---:|---:|
| **Human yes** | 8 | 5 |
| **Human no** | 0 | 12 |

- Human: yes 13 / no 12. A: yes 8 / no 17.
- Agreement: **80.0%** (20/25). Cohen's κ: **0.606** (p_e = 0.4928).

**Per-facet agreement (present/absent, n = 25)**

The paper convention (`facet_agreement.py`) blanks facets for every record a screener judged ineligible. Raw values are shown too; only F2 changes, because A recorded F2 on R2047 despite judging it ineligible.

| Facet | Human present | A present | Both | Human only | A only | Neither | Agreement | κ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| F1 | 5 | 1 | 1 | 4 | 0 | 20 | 84.0% | 0.286 |
| F2 raw | 5 | 4 | 3 | 2 | 1 | 19 | 88.0% | 0.595 |
| F2 paper convention | 5 | 4 | 3 | 2 | 0 | 20 | 92.0% | 0.706 |
| F3 | 2 | 3 | 2 | 0 | 1 | 22 | 96.0% | 0.779 |
| F4 | 1 | 1 | 1 | 0 | 0 | 24 | 100.0% | 1.000 |
| F5 | 2 | 2 | 2 | 0 | 0 | 23 | 100.0% | 1.000 |
| F6 | 3 | 2 | 2 | 1 | 0 | 22 | 96.0% | 0.779 |

No facet had zero variance. F4 and F5 each have only 1–2 positives, so their κ = 1.00 is based on very few positive cases.

**Disagreements (8 records)**
- R2047: A=no/F2 vs B=no/empty; why: facet retained to code no_evidence; blanked in paper κ.
- R2513: A=no/empty vs B=yes/F1; why: hybrid legal retrieval with benchmark gains; A read it as non-RAG IR.
- R0283: A=no/empty vs B=yes/F1; why: empirical hybrid/fusion retrieval for code generation, quantitatively evaluated.
- R0825: A=no/empty vs B=yes/F1; why: hybrid RAG evaluated on 40-question benchmark; A missed results.
- R1493: A=no/empty vs B=yes/F2; why: KG-grounded hallucination reduction evaluated on four benchmarks.
- R2567: A=yes/F1;F5;F3 vs B=yes/F1;F5; why: A added F3; quantized model alone is not resource-constrained RAG.
- R2852: A=no/empty vs B=yes/F2;F6; why: parametric-RAG study with new benchmark and faithfulness analysis.
- R0066: A=yes/F2 vs B=yes/F1;F2; why: hybrid retrieval is core; A omitted F1.

**Repo convention note (not a data-quality defect)**
- **171 / 2,362** ineligible A rows retain `facets` intentionally. They break down as **151 `no_evidence`** (facet present, evidence absent), **19 `out_of_scope`** (facet + evidence present, still ineligible), and **1 `authors_prior`**. The sampled example is **R2047** (A: no/F2).
- `fix_eligibility_reasons.py` uses the retained facet to distinguish `no_evidence`/`out_of_scope` from `no_core_facet`. Clearing those facets would recode 170 rows as `no_core_facet` and change PRISMA counts from `no_evidence=151, no_core_facet=930, out_of_scope=19` to `no_evidence=0, no_core_facet=1100, out_of_scope=0`.
- `facet_agreement.py` already blanks facets for ineligible records before computing the published kappas; `mapping_stats.py`/`fig_facets.pdf` count facets only among eligible records; `core_stats.py` does not read `eligibility_final.csv`. The 171 rows therefore do **not** affect the paper's facet figures or published kappas.
- All five eligibility disagreements are human-yes/A-no; there were no human-no/A-yes cases.

**Sanity line**
`Stage-2 total: 2362 | Sampled: 25 | Labeled: 25 | Missing abstracts: 0 | Seed: 42 | Blind: yes`

---

## Prompt B — Local-RAG extraction audit

**Data and protocol**
- Extraction file: `extraction.csv` — 108 rows total; Local-RAG subset = 50 IDs from `core_stats.json["local_rag_ids"]`.
- Actual A fields: `hybrid`, `abstention`, `citation`, `attack_test` (mapped to `screener_A_*`).
- `full_text_available` / `pdf_path` are not present; `source` (`fulltext` / `abstract`) was used as the full-text indicator. The 50-study set has **27 fulltext / 23 abstract**.
- Because ≥15 studies have full text, **15** were sampled (`random_state=42`): **8 full-text, 7 abstract-only**.
- Full texts were read from the arXiv HTML pages; **8/8 retrieved**, **0 source-unavailable**, 0 missing abstracts.
- **Blind extraction audit completed — screener_A columns were hidden during judgment.**

**Per-field agreement**

| Field | Agreement | Unweighted κ | Linear-weighted κ |
|---|---:|---:|---:|
| hybrid | 93.3% (14/15) | 0.842 | — |
| attack_exp | 100.0% (15/15) | 1.000 | — |
| abstention | 86.7% (13/15) | 0.615 | 0.706 |
| citations | 80.0% (12/15) | 0.505 | 0.672 |

**Contingency tables (rows = human, columns = A)**

Hybrid:
| | A no | A yes |
|---|---:|---:|
| Human no | 4 | 0 |
| Human yes | 1 | 10 |

Attack experiment:
| | A no | A yes |
|---|---:|---:|
| Human no | 13 | 0 |
| Human yes | 0 | 2 |

Abstention:
| | A no | A partial | A yes |
|---|---:|---:|---:|
| Human no | 11 | 2 | 0 |
| Human partial | 0 | 1 | 0 |
| Human yes | 0 | 0 | 1 |

Citations:
| | A no | A partial | A yes |
|---|---:|---:|---:|
| Human no | 10 | 3 | 0 |
| Human partial | 0 | 0 | 0 |
| Human yes | 0 | 0 | 2 |

**Mismatches (6 field-level rows)**
- R0970 hybrid: A=no vs B=yes; why: abstract explicitly combines PubMedBERT dense, BM25, and weighted RRF.
- R1355 abstention: A=partial vs B=no; why: sufficiency gate falls back to multi-chunk answer; no refusal path.
- R1673 abstention: A=partial vs B=no; why: deflection reduced, but no explicit unanswerable-query abstention mechanism.
- R1642 citations: A=partial vs B=no; why: provenance IDs are internal audit metadata, not answer-level citations.
- R2825 citations: A=partial vs B=no; why: no citation feature; citation generation only cited as related work.
- R1355 citations: A=partial vs B=no; why: groundedness check with fallback, but no source-attributed citations.

**Sanity line**
`Local-RAG set size: 50 | Sampled: 15 | Full-text: 8 | Abstract-only: 7 | Seed: 42 | Blind: yes`

---

## Caveats

- Both audits use small samples (25 and 15); per-facet and per-field κ are unstable, especially where positives are rare (Stage-2 F4/F5; Local-RAG attack/citations).
- Stage-2 A's retained facets on ineligible rows are intentional (151 `no_evidence`, 19 `out_of_scope`, 1 `authors_prior`), not dirty data; the raw F2 disagreement (R2047) disappears under the paper's blanking convention, and clearing the field would corrupt PRISMA reason counts.
- R2513 is a scope-boundary disagreement: A treated pure legal case retrieval as outside RAG/document QA; B treated hybrid retrieval as F1. The codebook's F1 wording ("for RAG or document QA") supports A's reading, so this row should be adjudicated rather than assumed to be an A error.
- In Prompt B, unweighted κ penalizes `partial` vs `no` as a full disagreement; linear-weighted κ is higher for abstention (0.706 vs 0.615) and citations (0.672 vs 0.505), reflecting near-misses rather than random error.
