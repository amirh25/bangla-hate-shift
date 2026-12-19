# bangla-hate-shift

Code and data for the undergraduate thesis

**Why Bangla Hate Speech Models Fail Across Datasets: A Leakage-Aware, Controlled Study of Dataset, Dialect and Script Shift**
Amir Hamza, Department of Computer Science and Engineering, Metropolitan University, Sylhet, Bangladesh (2026).

> **Content warning.** The benchmark contains offensive and hateful language in Bangla and Sylheti. It is released only for research on detecting such content.

## What this repository contains

| Folder | Contents |
| --- | --- |
| `benchmark/` | **Sylheti parallel benchmark**: 2,985 Sylheti translations of BD-SHS test sentences, with labels and source IDs |
| `splits/` | BIDWESH provenance map, the leak-free BD-SHS test flags (2,021 sentences), the BIDWESH 80:10:10 split, label-mapping coverage and the harmonization log |
| `code/` | The full pipeline (audit, harmonization, baselines, BanglaBERT, analysis, figures) |
| `results/` | All result tables (CSV), predictions for the Sylheti experiments, and the figures used in the thesis |
| `data/` | Empty. Put the original datasets here (see `data/README.md`) |

The original BD-SHS, BanTH and BIDWESH texts are **not** included. Download them from their authors (links in `data/README.md`).

## Key files

- `benchmark/sylheti_parallel.csv` — one row per sentence: `bidwesh_row_id`, `bdshs_test_index` (row of the source sentence in BD-SHS `test.csv`), `Sylheti`, the binary label, the four Tier-2 categories, and the BIDWESH split of the row.
- `splits/bdshs_test_leakfree_flags.csv` — every BD-SHS test sentence (after deduplication) with `leak_free = 1` for the 2,021 sentences that no BIDWESH row was translated from.
- `splits/bidwesh_provenance.csv` — for each of the 3,061 BIDWESH rows: source split, source index, alignment similarity and metadata agreement (text columns removed).

### How the BIDWESH rows and the leak-free test set are counted

| Step | Count |
| --- | --- |
| BIDWESH rows | 3,061 |
| Source in BD-SHS test / train / val / unresolved | 2,991 / 10 / 1 / 59 |
| Rows dropped (source in train or val) | 11 → 3,050 rows kept |
| Distinct BD-SHS test sentences behind the 2,991 test-sourced rows | 2,985 (= parallel benchmark) |
| BD-SHS test sentences flagged (all alignment positions, incl. 23 extra conservative ones) | 3,008, of which 3,006 survive deduplication |
| Leak-free BD-SHS test set | 5,027 − 3,006 = **2,021** |

The harmonized corpus has 90,664 records (BD-SHS 50,276 + BanTH 37,338 + BIDWESH 3,050 rows); counting each BIDWESH dialect version separately gives 96,763 texts.

## Reproduce

Python 3.10+.

```bash
pip install -r requirements.txt
# 1. put the seven original CSV files in data/ (see data/README.md)
# 2. provenance audit (about 10 minutes on a CPU)
mkdir -p harmonized work && cd work && python ../code/step0c_monotonic_alignment.py ../data && cp bidwesh_provenance.csv ../harmonized/ && cd ..
# 3. cleaning, label harmonization, splits, leak-free test set
python code/step1_harmonize.py data harmonized
python code/build_parallel_5way.py harmonized benchmark/sylheti_parallel.csv
# 4. lexical baselines (M1, M2) and analysis
python code/step2_baselines.py harmonized results
python code/step3_error_analysis.py harmonized results data
python code/step6_sylheti.py
python code/step7_sylheti_identical_check.py
python code/step4_figures.py harmonized results
```

BanglaBERT (GPU): after step 3, zip this folder (including `harmonized/`) as `thesis_package.zip` with a top-level folder named `thesis_package`, then open `code/run_banglabert_kaggle_colab.ipynb` on Kaggle or Colab and run all cells. `step5_banglabert_experiments.py` runs Protocols A–D with seeds 42, 100 and 2026; `step5b_banglabert_sylheti.py` adds the Sylheti experiments.

## Main results (Macro-F1, %)

| | M2 (word + char TF-IDF + LR) | BanglaBERT (3 seeds) |
| --- | --- | --- |
| In-domain, BD-SHS leak-free test | 89.49 | 91.10 |
| Drop on parallel dialect text: Barishal / Sylheti / Noakhali / Chittagong | −1.74 / −2.28 / −3.78 / −9.40 | −1.26 / −1.26 / −3.11 / −9.92 |
| Drop, Bangla-script translation → original Banglish (BanTH) | −26.94 | −2.59 |
| Leakage inflation, BIDWESH → BD-SHS (full vs. leak-free test) | +8.23 | +4.99 |

## Notes and limitations

- The dialect texts (BIDWESH and the Sylheti set) are translations of BD-SHS comments, not naturally written dialect comments.
- The BanTH Bangla-script version is a translation of the Banglish comments, so the script comparison mixes script change with translation.
- The Sylheti translations were made by eight native speakers following written guidelines; no formal quality rating was carried out. 93 short sentences are identical to the standard source; excluding them changes the Sylheti drop by at most 0.16 points (`results/sylheti/sylheti_identical_check.csv`).

## Licence

- Code: MIT (see `LICENSE`).
- Sylheti benchmark, splits and result files: CC BY 4.0 (see `DATA_LICENSE.md`). The Sylheti sentences are translations of BD-SHS sentences (MIT licence), and BIDWESH is used under CC BY 4.0.

## Citation

See `CITATION.cff`. Please also cite BD-SHS, BanTH and BIDWESH if you use their data.
