# Project Audit — Customer Churn Prediction

> **Update 2026-12-17 (current state):** This file records an earlier 51-cell audit and is kept for history.
> The project has since been revised to address the detailed external evaluation: the notebook is now 62 cells
> (38 code, 24 markdown; 0 errors), the dataset copy is inside the project (`churn-ml-data.csv`), the report was
> rebuilt (26 pages, 16 supporting tables and appendices), and new evidence artefacts were added:
> `supplement.json`, `model.joblib`, `sample_predictions.csv` and a regenerated `Customer_Churn_Source_Code.pdf`
> (14 pages, 38 code cells). F8 (persisted model/inference example) is now implemented. See `README.md` and
> `Customer_Churn_Report.pdf` for the current, authoritative description; statements below about 51 cells or
> optional F8 are superseded.
>
> - **Date:** 2026-12-05
- **Scope:** Full re-check of the assignment brief, all deliverables, the notebook, report (DOCX/PDF), README, JSON artifacts, and figures.
- **Method:** Re-read the brief and data dictionary; static inspection of every file; a clean-room execution of the notebook in a fresh copy with the JSON/figures deleted; cross-checked report tables against `results.json`; verified the DOCX/PDF.
- **Verdict:** All three required deliverables and all nine workflow steps are present, and the analysis is exactly reproducible. The methodological finding (test-based threshold selection) and all low-risk polish items have been fixed; **all findings are now resolved or explicitly optional**.

---

## 0. Resolution update (2026-12-05)

| Finding | Status |
|---|---|
| F1 — thresholds selected on the test set | **FIXED** — §6.1 uses training OOF; §8 selects cost-optimal `0.2867` and OOF recall-70 `0.42`, then applies them once to test |
| F2 — report says 0.848 vs actual 0.847 | **FIXED** in report §5.3 |
| F3 — tables not numbered/captioned | **FIXED** — Tables 1–4 captioned |
| F4 — DOCX images vs `figures/` mismatch | **FIXED** — all 12 DOCX images now match `figures/` |
| F5 — student/course/institution details | **FIXED** — Vihaan / Machine Learning Internship / Zeravia |
| F6 — cwd-dependent paths | **FIXED** — upward search for `churn-ml-data.csv` |
| F7 — README missing `ipykernel` | **FIXED** — README and `requirements.txt` |
| F8 — no persisted model / inference example | Optional, not implemented |
| F9 — subgroup fairness metrics | Optional, not implemented |
| F10 — NumPy citation / requirements file | **FIXED** — NumPy reference and `requirements.txt` |

New verified operating points on the test set (thresholds frozen from training OOF):
cost-optimal `0.2867` → 60 TP / 31 FP / 18 FN / 425 TN (P 0.659, R 0.769, F1 0.710);
OOF recall target `0.42` → 51/5/27/451 (P 0.911, R 0.654, F1 0.761). The test set is
used only for the required baseline benchmark, the final model evaluation, and the
post-hoc permutation-importance check; never for preprocessing, model selection or
threshold choice.

---

## 1. How this was checked

1. Re-read `Customer_Churn_ML_Assignment.doc` and `Customer_Churn_Column_Definitions.doc`.
2. Inventoried all deliverables and checked required sections, figures, tables and numbers.
3. Ran the notebook from scratch in `/tmp/opencode/audit` with `results.json`, `eda.json`, `logreg_coefs.json` and `figures/` deleted:
   - 51 cells (29 code, 22 Markdown), **0 errors, 0 stderr**, ~35 s.
   - Regenerated all 3 JSON files **byte-for-byte identical** to the repository copies (including `perm_importance`).
   - Regenerated all 12 figures.
4. Cross-checked report Tables 1–3 against `results.json` — all values match at the displayed precision.
5. Compared the images embedded in the DOCX against `figures/`.
6. Checked the DOCX/PDF open correctly, page count, captions and the dataset path.

---

## 2. Clean-room reproducibility

| Check | Result |
|---|---|
| Fresh notebook execution | 51 cells, **0 errors**, 0 stderr |
| `results.json` after rerun | **Exact match** (all fields, including permutation importance) |
| `eda.json` after rerun | **Exact match** |
| `logreg_coefs.json` after rerun | **Exact match** (69 coefficients) |
| Figures generated | 12/12 |
| Report tables vs `results.json` | Match (Tables 1–3) |

This is a strong result: the notebook is genuinely reproducible, not just "it ran once".

---

## 3. Requirements confirmation

### 3.1 Deliverables

| # | Requirement | Evidence | Status |
|---|---|---|---|
| 1 | Reproducible `.ipynb` with clear sections | `Customer_Churn_Prediction.ipynb`, sections 0–10 mapped to Steps 1–9 | **PASS** |
| 2 | Report in DOC/PDF with framing, audit, EDA, model comparison, final metrics, interpretation, recommendations, limitations | `Customer_Churn_Report.docx` + `.pdf` (15 pages) | **PASS** (see F2/F3) |
| 3 | README with run instructions, seed, package versions, dataset location | `README.md` | **PASS** (see F6 note) |

### 3.2 Required workflow (Steps 1–9)

| Step | Requirement | Evidence | Status |
|---|---|---|---|
| 1 | Define problem, target, unit, type, success criterion, accuracy limitations, FN/FP costs | Notebook §1; report §2 | **PASS** |
| 2 | Load and audit shape, dtypes, duplicates, missing, target distribution, describe, unusual values, consistent encoding | Notebook §2; report §3.1 | **PASS** |
| 3 | EDA with labelled charts: overall, plans, support calls, usage distributions, geography; ≥3 observations | Notebook §3, fig1–fig5, 4 observations; report §4 | **PASS** |
| 4 | Separate target, encode categoricals, stratified split with seed, train-only preprocessing in a pipeline, handle charge redundancy | Notebook §4; report §3.3–3.4 | **PASS** |
| 5 | Dummy baseline with test performance | Notebook §5; report §5.1 | **PASS** |
| 6 | ≥2 models incl. interpretable + ensemble, CV tuning, explain parameters | Notebook §6; report §5.2 | **PASS** |
| 7 | Handle imbalance (weights/threshold/sampling), fair comparison, no pre-split sampling | Notebook §7; report §5.3 | **PASS** |
| 8 | Final test evaluation: CM, precision, recall, F1, ROC-AUC, PR-AUC, ROC/PR curves; business-justified threshold | Notebook §8; report §6 | **PASS with caveat — see F1** |
| 9 | Explain drivers, careful causality language, ≥3 actions linked to patterns, fairness/privacy/limitations/monitoring | Notebook §9; report §7–§9 | **PASS** |

### 3.3 Minimum report structure

| Required section | Present? |
|---|---|
| Title and student details | Title yes; **student details blank (F5)** |
| Executive summary | Yes |
| Problem statement and success metric | Yes |
| Data understanding and preparation | Yes |
| Exploratory analysis | Yes |
| Modelling approach | Yes |
| Results and model selection | Yes |
| Churn-driver explanation | Yes |
| Business recommendations | Yes |
| Limitations and ethics | Yes |
| References and appendix | Yes (Appendices A and B) |

### 3.4 Academic / technical expectations

| Expectation | Status | Note |
|---|---|---|
| Own analysis and citations | **PASS** | sklearn, pandas, matplotlib, Saito cited; NumPy not cited (minor) |
| Label all figures and tables | **PARTIAL** | Figures captioned; tables not numbered/captioned (F3) |
| Fixed random seeds | **PASS** | Seed 42 used throughout |
| Keep test set untouched until final evaluation | **AT RISK** | Thresholds selected on test (F1) |
| No Churn-derived features | **PASS** | `X` drops `Churn`; only charge columns are dropped, and they derive from minutes |
| State assumptions/limitations honestly | **PASS** | Report §9 |

### 3.5 Rubric coverage (100 marks)

| Criterion | Marks | Covered? |
|---|---|---|
| Problem framing and business understanding | 10 | Yes (notebook §1, report §2) |
| Data audit, cleaning, reproducibility | 15 | Yes (notebook §2/§4/§10, README) |
| Exploratory analysis and insights | 15 | Yes (notebook §3, report §4) |
| Feature preparation and leakage prevention | 15 | Yes (notebook §4; note F1 is evaluation-side, not feature leakage) |
| Modelling, validation, imbalance handling | 20 | Yes (notebook §5–§7) |
| Evaluation, threshold choice, interpretation | 15 | Yes, but **F1 affects the rigour of threshold choice** |
| Business recommendations, ethics, communication | 10 | Yes (notebook §9, report §8–§9) |

---

## 4. Findings (errors / inconsistencies / risks)

Severity: **High** = should fix before submission · **Medium** = hurts rigour or consistency · **Low** = polish.

### F1 — Test set reused to choose thresholds (Medium–High; requirement at risk)

**What happens**
- Notebook §6.1 calls `predict_proba(X_test)` and reports both models at 0.50 and at each model's best-F1 threshold.
- Notebook §8 computes the cost-optimal threshold with `cost_optimal_threshold(y_test, final_prob)` and the recall-≥0.70 threshold with `recall_at_least_threshold(y_test, final_prob)` — both use the **test labels**.
- Report §3.4 says: *"The test set was held out and touched only once, for the final evaluation."* That statement is not accurate once §6.1 and the threshold search are considered.

**Why it matters**
- The brief explicitly says: *"Evaluate only once on the untouched test set after selection"* and *"Keep the test set untouched until final evaluation."*
- Optimising the operating threshold on the same test predictions that are then reported makes the final precision/recall/F1 slightly optimistic (selection bias).
- It also weakens the claim in the report.

**Recommended fix (best)**
1. Freeze the model/params from CV.
2. Produce out-of-fold probabilities on the **training** set (`cross_val_predict` with the frozen pipeline, or a dedicated validation split).
3. Choose `thr_cost` and `thr_recall70` on those out-of-fold predictions.
4. Apply the frozen thresholds to the test set once and report the final metrics.
5. Use CV metrics (not test) for the candidate comparison in §6.1, or move that comparison after the final test evaluation and relabel it as descriptive.

If time is short, at minimum correct the report wording and acknowledge that thresholds were selected on test.

### F2 — Rounding inconsistency for RF CV PR-AUC (Low)

Report §5.3 says *"cross-validated PR-AUC was 0.848 without weighting"*, but the computed value is `0.847457…` → **0.847** (and the report itself uses 0.847 in §5.2 and §6.1).
**Fix:** change `0.848` to `0.847` in §5.3.

### F3 — Tables are not labelled (Low–Medium)

The brief says *"Label all figures and tables."* The report has 12 numbered figure captions but **no numbered table captions** (`Table 1`, `Table 2`, …). The four tables have headers but no caption/title.
**Fix:** add captions such as *"Table 1. Test-set comparison at the default and best-F1 thresholds."*, *"Table 2. Operating points of the final model."*, *"Table 3. Permutation importance."*, *"Table 4. Data dictionary."*

### F4 — Report images vs `figures/` folder are not the same files (Low)

The DOCX embeds the original 29-Nov figures for `fig1`–`fig11`; `figures/` now contains notebook-regenerated versions. Only **Figure 12** matches exactly (it was reconciled). The numbers and narrative are consistent; this is a provenance/styling mismatch, not a data error.
**Fix (choose one):** regenerate all report figures from the notebook (as done for Fig 12), or keep an explicit `figures_report/` archive of the embedded originals and document it in the README.

### F5 — Student / course / institution details are blank (Must fix)

The report title page, notebook title block and README all contain `____________` placeholders. The minimum report structure requires **title and student details**.
**Fix:** fill these in before submission.

### F6 — Notebook paths depend on the launch directory (Low–Medium)

`BASE_DIR = Path.cwd()`, `DATA_PATH = BASE_DIR.parent / "churn-ml-data.csv"`. If Jupyter is started outside `churn_assignment/`, the CSV is not found. The README mitigates this by instructing the user to run from the folder, but the notebook itself is brittle.
**Fix:** resolve the data file robustly (e.g. search upward from the notebook folder for `churn-ml-data.csv`) or add a clear guard/error message in the config cell.

### F7 — README install line misses `ipykernel` (Low)

The README installs `jupyter nbformat nbclient` but headless execution also needs `ipykernel` (a kernel). It is present in the current environment, but a fresh user may hit a "No kernels available" error.
**Fix:** add `ipykernel` to the install command.

### F8 — No persisted model or scoring example (Low)

The brief's expected outcome is *"a validated classifier that outputs a churn probability for each customer."* The notebook demonstrates `predict_proba`, but no model artifact (e.g. `joblib.dump`) or small inference example is saved.
**Fix:** optionally save the fitted pipeline and show scoring 3–5 example customers (including `handle_unknown="ignore"` behaviour).

### F9 — Fairness analysis is qualitative only (Low)

§9 discusses fairness/privacy well, but there are no subgroup metrics. A short table of churn rate / recall by state or area code (with small-sample caveats) would strengthen the ethics section.
**Fix:** optional; keep the existing small-sample warning.

### F10 — Minor citation/completeness polish (Low)

- NumPy is used but not in the references; the dataset/brief could be cited explicitly as a data source.
- `requirements.txt` is absent (README versions are exact, so this is optional).

---

## 5. Prioritised action list

**Before submission**
1. ~~Fill in student/course/institution details (F5).~~ **Done.**
2. ~~Choose thresholds on training-only OOF predictions, then evaluate test once (F1).~~ **Done.**
3. ~~Fix the `0.848` → `0.847` rounding in report §5.3 (F2).~~ **Done.**

**Recommended**
4. ~~Add numbered table captions (F3).~~ **Done.**
5. ~~Unify report figures with `figures/` (F4).~~ **Done — all 12 match.**
6. ~~Add `ipykernel` to the README install line (F7).~~ **Done.**
7. ~~Make notebook paths robust to launch directory (F6).~~ **Done.**

**Optional (not required by the brief)**
8. Save the model and add an inference example (F8). Not done.
9. Add subgroup fairness metrics (F9). Not done.
10. ~~Add NumPy/dataset citations and a `requirements.txt` (F10).~~ **Done.**

---

## 6. What passed cleanly

- Dataset audit: 2,666 × 20, 0 duplicates, 0 missing, 388 churners (14.55%), 51 states, area codes {408, 415, 510}, zero-usage rows retained.
- Charge/minute redundancy correctly identified and removed; no target leakage.
- Stratified 80/20 split reproduces 2,132 / 534 with seed 42.
- Baseline, LR and RF metrics, CV scores, thresholds and permutation importance all reproduce exactly from a clean run.
- Report Tables 0–2 match `results.json`; dataset path is correct; PDF renders the updated Figure 12 and table correctly.
- Business recommendations (6) are linked to observed patterns; limitations/fairness/privacy/monitoring are covered.

---

## 7. Files inspected

`churn-ml-data.csv`; `Customer_Churn_ML_Assignment.doc`; `Customer_Churn_Column_Definitions.doc`;
`churn_assignment/Customer_Churn_Prediction.ipynb`; `Customer_Churn_Report.docx`;
`Customer_Churn_Report.pdf`; `README.md`; `NOTEBOOK_BUILD_PLAN.md`; `results.json`;
`eda.json`; `logreg_coefs.json`; `figures/fig1..fig12.png`.

## 8. Limits of this audit

- The clean-room rerun used the same Python/scikit-learn versions as the repository (Python 3.14, scikit-learn 1.9.1). Cross-version bit-for-bit reproducibility of permutation importance is not guaranteed.
- Fairness/discrimination was assessed from the written discussion and available fields; no external protected-attribute data exists in the dataset.
- This audit created this file only; it did not modify the notebook, report, README or artifacts. The fixes above are recommendations.
