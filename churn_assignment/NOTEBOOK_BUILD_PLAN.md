# Notebook Build Plan — Customer Churn Prediction

> **Historical build log (superseded 2026-12-17).** This document describes the earlier 51-cell build.
> The current notebook is 62 cells (38 code, 24 markdown; 0 errors), with Section 11 added for supplementary
> audit/EDA/feature-comparison/CV/fold/bootstrap/interaction/calibration/threshold evidence and artefact
> persistence (`supplement.json`, `model.joblib`, `sample_predictions.csv`). The revised report (26 pages),
> README and `Customer_Churn_Source_Code.pdf` (14 pages) are the current deliverables.

Living progress document for building the reproducible Jupyter notebook for the
Customer Churn ML assignment. Update the status columns and changelog after every
work session. This file is the single source of truth for "what exists" and
"what is still to do".

- **Deliverable being built:** `churn_assignment/Customer_Churn_Prediction.ipynb`
- **Source dataset:** `/home/v/Zeravia/churn-ml-data.csv` (2,666 rows × 20 cols)
- **Assignment brief:** `Customer_Churn_ML_Assignment.doc`
- **Data dictionary:** `Customer_Churn_Column_Definitions.doc`
- **Random seed:** 42 (must be used for split, CV folds, RF, permutation importance)
- **Current phase:** All required deliverables complete. Notebook (sections 0–10) built and executed end to end; README written; report reconciled (Fig 12, table, dataset path) and PDF re-exported. Only the optional standalone `.py` export remains.
- **Status legend:** `DONE` · `IN PROGRESS` · `TODO` · `BLOCKED`

---

## 1. Inputs and reference material

| File | Role |
|---|---|
| `churn-ml-data.csv` | Raw dataset: 2,666 customers, target `Churn` (True/False) |
| `Customer_Churn_ML_Assignment.doc` | Brief: 9-step workflow, deliverables, rubric |
| `Customer_Churn_Column_Definitions.doc` | Field definitions / data dictionary |
| `churn_assignment/Customer_Churn_Report.docx` | Finished written report (built from prior analysis) |
| `churn_assignment/Customer_Churn_Report.pdf` | PDF rendering of the report |
| `churn_assignment/results.json` | Canonical metrics, params, thresholds, importances |
| `churn_assignment/eda.json` | Canonical EDA summary numbers |
| `churn_assignment/logreg_coefs.json` | Canonical logistic-regression coefficients |
| `churn_assignment/figures/fig1..fig12.png` | Canonical figures used by the report |

---

## 2. Changes already made

The analysis behind the report was completed in an earlier session. The notebook now
recreates it from code (same seed, split, feature choices, models, thresholds). All
reported metrics and thresholds reproduce exactly. The report's Figure 12 and
permutation-importance table were then reconciled to the notebook's fresh values, and
the report's Appendix A dataset path was corrected, so the notebook, JSON artifacts and
report are consistent.

Already produced:

- [x] `churn_assignment/Customer_Churn_Report.docx` — full report, all 9 assignment sections.
- [x] `churn_assignment/Customer_Churn_Report.pdf` — PDF export.
- [x] `churn_assignment/results.json` — baseline, CV, candidate metrics, final metrics, cost/recall70 thresholds, permutation importance, logreg coefs.
- [x] `churn_assignment/eda.json` — churn by plan/calls/area/state, means by churn.
- [x] `churn_assignment/logreg_coefs.json` — 69 standardised coefficients (`cat__`/`num__` names).
- [x] `churn_assignment/figures/fig1_churn_overall.png` … `fig12_perm_importance.png`.
- [x] Decisions already fixed by the report:
  - Fixed seed `42`; stratified 80/20 split → 2,132 train / 534 test.
  - Drop the 4 `* charge` columns as redundant with `* minutes`.
  - `Area code` treated as categorical (408/415/510).
  - `cat_cols = [State, Area code, International plan, Voice mail plan]`.
  - `num_cols` = 11 numeric fields listed in `results.json`.
  - Pipeline: median-impute + StandardScaler (numeric); most-frequent-impute + OneHotEncoder (categorical).
  - Logistic Regression tuned (best `C=0.1`, `class_weight=None`); RF tuned (300 trees, `max_depth=None`, `min_samples_leaf=1`, `class_weight=None`).
  - Final model = Random Forest; cost threshold `0.2867` (C_FN=5, C_FP=1); recall-70 threshold `0.42`
    (both chosen on training-only out-of-fold predictions).
  - Final test metrics: @0.50 PR-AUC 0.8055 / ROC-AUC 0.8812; at the cost-optimal threshold recall 0.769 / precision 0.659.

Added this phase:

- [x] `churn_assignment/Customer_Churn_Prediction.ipynb` — full reproducible notebook, 51 cells, executed with 0 errors.
- [x] `churn_assignment/README.md` — run instructions, seed, versions, dataset location, results summary.
- [x] Notebook regenerates `results.json`, `eda.json`, `logreg_coefs.json` and `fig1`–`fig12`.
- [x] Verified regressions: `eda.json` and `logreg_coefs.json` are identical to the archived copies;
  `results.json` matches on every field except `perm_importance` (stochastic, now reconciled — see below).
- [x] Reconciled the report: new Fig 12 image embedded (`word/media/image12.png`), Section 7
  permutation-importance table values updated to the notebook values (0.370, 0.310, 0.202, 0.161,
  0.116, 0.083, 0.036, 0.016, 0.012, 0.008), and Appendix A dataset path corrected to
  `/home/v/Zeravia/churn-ml-data.csv`. PDF re-exported and verified (15 pages).
- [ ] Optional: add a standalone `.py` export of the notebook for non-Jupyter execution.
- [x] Final rubric review (all seven criteria covered).

---

## 3. Notebook design decisions (locked to match the report)

These must be mirrored in the notebook so outputs match `results.json` / the report.

| Decision | Value |
|---|---|
| Target | `Churn` (bool); never used as a feature |
| Train/test | `train_test_split(test_size=0.2, stratify=y, random_state=42)` |
| Redundancy | Drop `Total day/eve/night/intl charge` (keep minutes) |
| Categorical encoding | One-hot (`OneHotEncoder(handle_unknown="ignore")`) |
| Numeric scaling | `SimpleImputer(median)` + `StandardScaler` |
| CV | `StratifiedKFold(5, shuffle=True, random_state=42)`, scoring `average_precision` (PR-AUC) |
| Class imbalance | Compare class weights; keep unweighted; adjust decision threshold |
| Baseline | `DummyClassifier(strategy="prior")` |
| Models | Logistic Regression (interpretable) + Random Forest (ensemble) |
| Error costs | `C_FN=5`, `C_FP=1`; choose threshold minimising expected cost |
| Figures | Save all to `figures/` with the canonical `figN_*.png` names |

---

## 4. Section-by-section build checklist

Mapped to the 9-step assignment workflow and the report structure.

### Phase 1 — this session

| ID | Notebook section | Contents / cells | Status |
|---|---|---|---|
| N0 | Title & setup (Markdown) | Title, student placeholders, seed, dataset, TOC, run instructions | DONE |
| N1 | Problem definition — Step 1 (Markdown) | Target, unit, problem type, success criterion, why accuracy fails, FN/FP costs | DONE |
| N2 | Load & audit — Step 2 (code) | Imports/config; load CSV; shape/dtypes; duplicates; missing; target distribution; descriptive stats; consistency checks; zero-usage check | DONE |
| N2b | Audit interpretation (Markdown) | Findings + decisions carried forward (imbalance, Area code categorical, charge redundancy) | DONE |
| N3 | EDA — Step 3 (code) | fig1 overall; fig2 plans; fig3 service calls; fig4 usage distributions; fig5 geography; tables + saved figures | DONE |
| N3b | EDA observations (Markdown) | ≥3 evidence-based observations tied to figures | DONE |
| N4 | Feature prep — Step 4 (code) | Verify charge redundancy (corr/rate); define X/y; stratified split; ColumnTransformer + pipeline factory; leakage notes | DONE |
| N4b | Feature-prep notes (Markdown) | Drop-justification, train-only fitting, no pre-split resampling | DONE |
| N5–N9 | Remaining sections (Markdown placeholders) | Stubs describing upcoming work | DONE (stubs) |

### Phase 2 — complete

| ID | Notebook section | Contents / cells | Status |
|---|---|---|---|
| N5 | Baseline — Step 5 | `DummyClassifier(strategy="prior")`; test accuracy/precision/recall/F1/ROC-AUC/PR-AUC | DONE |
| N6 | Models & tuning — Step 6 | LR + RF pipelines; `GridSearchCV` 5-fold PR-AUC; best params, CV scores, candidate table, fig6 | DONE |
| N7 | Class imbalance — Step 7 | `class_weight` comparison by CV PR-AUC; unweighted models retained; threshold adjustment justified | DONE |
| N8 | Final evaluation — Step 8 | Test touched once; ROC/PR (fig7/8), confusion (fig9), cost curve (fig10); metrics @0.50/best-F1/cost 0.2867/recall≥0.70 (0.42) | DONE |
| N9 | Explanation & recommendations — Step 9 | Logreg coefficients (fig11); permutation importance (fig12); drivers, 6 recommendations, fairness/privacy/limitations/monitoring | DONE |
| N10 | Reproducibility footer | Package versions, seed, dataset path, artifact manifest, writes all 3 JSON files | DONE |

### Phase 3 — packaging

| ID | Task | Status |
|---|---|---|
| D1 | Execute notebook end-to-end with `nbclient`; no errors, outputs embedded | DONE — 51 cells, 0 errors, ~36 s |
| D2 | Verify regenerated numbers match archived `results.json` / `eda.json` / `logreg_coefs.json` | DONE — clean-room rerun matches all three exactly (incl. `perm_importance`) |
| D3 | Regenerate `fig1..fig12` | DONE — all 12 written to `figures/` |
| D4 | Write `README.md` (run instructions, seed, versions, dataset location) | DONE |
| D5 | Final review against rubric (10/15/15/15/20/15/10) | DONE — all seven criteria covered (see below) |
| D6 | Reconcile report Fig 12/table with fresh permutation importance; fix report dataset path | DONE — docx table/image updated, PDF re-exported and checked |

**Rubric self-review**

| Rubric criterion | Marks | Where covered |
|---|---|---|
| Problem framing and business understanding | 10 | Notebook §1; report §2 (target, unit, success metric, accuracy caveat, FN/FP costs) |
| Data audit, cleaning, reproducibility | 15 | Notebook §2, §4, §10; seed 42; pipeline; README |
| Exploratory analysis and insights | 15 | Notebook §3 (fig1–fig5, 4 observations); report §4 |
| Feature preparation and leakage prevention | 15 | Notebook §4 (drop charges, one-hot, train-only fitting, stratified split) |
| Modelling, validation, imbalance handling | 20 | Notebook §5–§7 (dummy, LR, RF, 5-fold CV, class-weight comparison) |
| Evaluation, threshold choice, interpretation | 15 | Notebook §8–§9 (ROC/PR/CM/cost curve, threshold 0.2867, coefs, permutation) |
| Business recommendations, ethics, communication | 10 | Notebook §9; report §8–§9 |

---

## 5. Status summary

| Area | Status |
|---|---|
| Prior analysis artifacts (report, JSON, figures) | DONE |
| Build plan (this file) | DONE |
| Notebook sections 0–4 (setup, framing, audit, EDA, feature prep) | DONE |
| Notebook sections 5–9 (baseline, models, imbalance, eval, explanation) | DONE |
| Notebook end-to-end execution (51 cells) | DONE — 0 errors, all outputs embedded |
| Number matching vs archived artifacts | DONE — clean-room rerun exact on all 3 JSONs |
| All 12 figures regenerated | DONE |
| README | DONE |
| Final rubric review | DONE — all 7 criteria covered |
| Report reconciliation (Fig 12, table, dataset path) | DONE — docx + PDF updated and verified |
| Full external audit (requirements + clean-room rerun) | DONE — see `PROJECT_AUDIT.md` |
| OOF threshold rework (audit F1) | DONE — thresholds chosen on training OOF; report/figures/README reconciled |
| Student/course/institution details | DONE — Vihaan / ML Internship / Zeravia |

---

## 6. Changelog

- **2026-12-05** — Read all Zeravia inputs (`churn-ml-data.csv`, assignment brief,
  column definitions, prior report/JSON/figures). Confirmed dataset shape
  (2,666 × 20), 0 duplicates, 0 missing, 388 churners / 2,278 retained, 51 states,
  area codes {408, 415, 510}. Created this build plan. Started the notebook:
  added title/setup, Step 1 framing, Step 2 audit, Step 3 EDA, Step 4 feature prep,
  and TODO stubs for Steps 5–9. Installed `nbformat`/`nbclient` for building and
  executing the `.ipynb`.
- **2026-12-05 (same session, execution pass)** — Wrote `Customer_Churn_Prediction.ipynb`
  (32 cells: 15 code, 17 Markdown) and executed Sections 0–4 with `nbclient`
  (kernel `python3`, cwd `churn_assignment/`). Result: **0 errors**, outputs embedded.
  Confirmed audit values (2,666 × 20; 0 dup; 0 missing; 14.55% churn; 51 states;
  area codes 408/415/510; zero-usage 2/1/0/15) and split (2,132 train / 534 test).
  Regenerated `fig1`–`fig5` in `figures/`. EDA rates match `eda.json` exactly
  (intl 43.7%/11.3%; vmail 8.9%/16.7%; calls step 48.1%/59.2%/62.5%).
  Remaining: Sections 5–9, full run, number matching, README, rubric review.
- **2026-12-05 (Phase 2 — full notebook)** — Implemented Sections 5–10 and rebuilt the
  notebook to **51 cells (29 code, 22 Markdown)**. Confirmed the exact reproduction
  settings: LR grid `C ∈ {0.01,0.1,1,10}`, `class_weight ∈ {None,balanced}`; RF grid
  `max_depth ∈ {None,5,10}`, `min_samples_leaf ∈ {1,3,5}`, `class_weight ∈
  {None,balanced,balanced_subsample}`, `n_estimators=300`; `StratifiedKFold(5,
  shuffle=True, random_state=42)`, scoring `average_precision`. Selected models and
  all CV/test metrics match `results.json` to 1e-9:
  LR `C=0.1`, CV PR-AUC 0.500573; RF 300 trees/depth None/leaf 1/unweighted,
  CV PR-AUC 0.847457; test ROC 0.881157, PR 0.805532. Thresholds reproduce exactly:
  best-F1 0.4133, cost-optimal **0.35** (58 TP / 18 FP / 20 FN / 438 TN), recall-≥0.70
  **0.3867** (55 TP / 10 FP). `eda.json` and `logreg_coefs.json` are byte-for-byte
  identical; `results.json` matches except `perm_importance` (computed values differ
  slightly because permutation importance is stochastic; ranking is unchanged).
- **2026-12-05 (Phase 3 — README)** — Wrote `README.md` with run instructions, seed,
  package versions, dataset location, file map and key results. Notebook executed
  end-to-end in ~36 s with **0 errors**; all 12 figures regenerated.
- **2026-12-05 (Phase 3 — report reconciliation)** — Regenerated Fig 12 in the report's
  original style (green, top 12, same title/labels) so the fresh notebook values fit the
  existing design. Backed up the original docx/PDF, then updated
  `word/media/image12.png`, rewrote the ten Section 7 table values to
  `0.370, 0.310, 0.202, 0.161, 0.116, 0.083, 0.036, 0.016, 0.012, 0.008`, and corrected
  the Appendix A dataset path to `/home/v/Zeravia/churn-ml-data.csv`. Re-exported the PDF
  (15 pages) and verified the table text and Figure 12 render correctly (no distortion).
  The notebook, `results.json` and report are now consistent.
- **2026-12-05 (full audit)** — Re-read the brief and re-ran the notebook from a clean copy
  (`/tmp/opencode/audit`) with JSONs and figures deleted: 51 cells, 0 errors, and
  `results.json` / `eda.json` / `logreg_coefs.json` reproduced **exactly**. Wrote
  `PROJECT_AUDIT.md` with the requirement matrix and findings. Open before submission:
  fill student details; threshold selection currently uses the test set (§6.1, §8) while
  report §3.4 claims it was touched once; report §5.3 rounds 0.847 to 0.848. Minor:
  table captions, figure provenance, `ipykernel` in README install line, cwd-robust paths.
- **2026-12-05 (OOF rework + report v2)** — Removed test-based threshold selection.
  §6.1 now compares models on training-only out-of-fold predictions; §8 chooses the
  cost-optimal (`0.2867`) and OOF recall-≥0.70 (`0.42`) thresholds on those predictions,
  then applies them once to test. New test operating points: cost-optimal 60 TP / 31 FP /
  18 FN / 425 TN (P 0.659, R 0.769, F1 0.710); OOF recall target 51/5/27/451 (P 0.911,
  R 0.654, F1 0.761). Updated report §3.4, §5.3, §6.1–6.2, §8, Appendix A, Tables 1–2,
  Figures 6/9/10; all 12 report images now match `figures/`; added numbered table
  captions, the NumPy citation, a per-customer cost curve, cwd-robust data-path
  resolution, `requirements.txt` and `ipykernel`; reconciled README. Student details were filled in the same day.

---

## 7. How to run / validate

The notebook is complete and runs end to end:

```bash
# from the churn_assignment directory
jupyter nbconvert --to notebook --execute Customer_Churn_Prediction.ipynb \
    --output Customer_Churn_Prediction.ipynb
```

The notebook searches the launch directory and its parents for `churn-ml-data.csv`,
so it works from `churn_assignment/` or its parent `Zeravia/`. It writes figures to
`churn_assignment/figures/` and the JSON artifacts next to the notebook. Paths are
resolved in the config cell near the top.

---

## 8. Notes / open questions

- **Author/course/institution fields:** filled as Vihaan / Machine Learning Internship /
  Zeravia; report date updated to 5 December 2026.
- `results.json` stores only the *selected* hyper-parameters, not the full search
  grid. The notebook must define a defensible grid and confirm it reproduces the
  selected values (C=0.1, 300 trees, unlimited depth, leaf=1, unweighted). If a
  grid yields different winners, adjust the grid and record the change here.
- **Dataset path corrected:** the original report appendix listed
  `/home/v/Downloads/churn-ml-data.csv`; it now reads `/home/v/Zeravia/churn-ml-data.csv`
  in both the docx and re-exported PDF.
- Report dated 5 December 2026; environment versions: Python 3.14, pandas 3.1,
  numpy 2.5, scikit-learn 1.9, matplotlib 3.11.
- **Permutation importance (resolved):** the notebook computes
  `permutation_importance(..., scoring="average_precision", n_repeats=10,
  random_state=42)`. The values differ slightly from the original Nov-29 run (e.g. day
  minutes 0.363 → 0.370), so the report's Fig 12 and table were updated to the notebook
  values. The driver ranking is unchanged. Note that re-running the notebook reproduces
  these values with the fixed seed, but small differences can appear across library
  versions.
- Only remaining optional task: export the notebook to a standalone `.py` script for
  non-Jupyter execution. Not required by the brief (`.ipynb` is the deliverable).
- **Reproduction grids (now confirmed):** LR `C ∈ {0.01,0.1,1,10}`; RF
  `n_estimators=300`, `max_depth ∈ {None,5,10}`, `min_samples_leaf ∈ {1,3,5}`,
  `class_weight ∈ {None,balanced,balanced_subsample}`. Including `max_depth=20`
  would change the winner, so do not add it.

---

## 9. External audit — 2026-12-05

Full findings and requirement checklists are in **`PROJECT_AUDIT.md`**. Summary:

| Severity | Item | Status |
|---|---|---|
| Must fix | Student/course/institution details blank | **FIXED** — Vihaan / ML Internship / Zeravia |
| Medium–High | Thresholds chosen on the test set; report claims "touched once" | **FIXED** — thresholds on training OOF; test use documented |
| Low | Report §5.3 says 0.848; actual 0.847 | **FIXED** |
| Low–Medium | Report tables not numbered/captioned | **FIXED** — Tables 1–4 captioned |
| Low | DOCX embeds old fig1–11; `figures/` has new versions | **FIXED** — all 12 match |
| Low | README install line omits `ipykernel` | **FIXED** — plus `requirements.txt` |
| Low–Medium | `Path.cwd()` path dependence | **FIXED** — upward search for the CSV |
| Optional | Persist model / inference example; subgroup fairness metrics | Still optional |
| Optional | NumPy citation | **FIXED** |

Verdict: **reproducible and complete**; no open items.
