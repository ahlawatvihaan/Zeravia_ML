# Customer Churn Prediction

Machine-learning assignment: predict whether a telecommunications customer will churn so the retention team
can intervene early.

## Deliverables

| File | Description |
|---|---|
| `Customer_Churn_Prediction.ipynb` | Reproducible Jupyter notebook, all 9 assignment steps, executed with outputs |
| `Customer_Churn_Report.docx` | Written report (problem framing, audit, EDA, modelling, results, recommendations, ethics) |
| `Customer_Churn_Report.pdf` | PDF version of the report |
| `README.md` | This file |
| `results.json` | Canonical metrics, hyper-parameters, thresholds, importances |
| `eda.json` | EDA summary values |
| `logreg_coefs.json` | Standardised logistic-regression coefficients |
| `figures/` | All 12 figures (`fig1`–`fig12`) |
| `requirements.txt` | Pinned Python dependencies |
| `NOTEBOOK_BUILD_PLAN.md` | Build/progress log (what is done and what remains) |
| `PROJECT_AUDIT.md` | Independent requirements check and findings |

## Source dataset

`../churn-ml-data.csv` relative to this folder, i.e. `/home/v/Zeravia/churn-ml-data.csv`.
It has 2,666 rows and 20 columns; the target is `Churn` (True/False), with 388 churners (14.55%).

The data dictionary is in `../Customer_Churn_Column_Definitions.doc` and the brief in
`../Customer_Churn_ML_Assignment.doc`.

## Requirements

The notebook was executed with:

| Package | Version |
|---|---|
| Python | 3.14 |
| pandas | 3.1.1 |
| numpy | 2.5.5 |
| scikit-learn | 1.9.1 |
| matplotlib | 3.11.2 |

Install the core dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib jupyter nbformat nbclient ipykernel
```

or, for the exact versions used:

```bash
pip install -r requirements.txt
```

## How to run

The notebook locates `churn-ml-data.csv` by searching the current directory and its parents, so it works
when launched from `churn_assignment/` or from its parent `Zeravia/`. Running it from `churn_assignment/`
is still recommended; `figures/` and the JSON artifacts are written next to the notebook.

Interactive:

```bash
jupyter notebook Customer_Churn_Prediction.ipynb
```

Headless (re-executes every cell and embeds fresh outputs):

```bash
jupyter nbconvert --to notebook --execute Customer_Churn_Prediction.ipynb \
    --output Customer_Churn_Prediction.ipynb
```

The notebook rewrites `results.json`, `eda.json`, `logreg_coefs.json` and `figures/fig1`–`fig12` when it
runs.

## Reproducibility

- **Random seed:** `42`, used for the train/test split, 5-fold cross-validation, the Random Forest and
  permutation importance.
- **Split:** stratified 80/20 → 2,132 training / 534 test customers.
- **Feature preparation:** drop the four redundant `* charge` columns; treat `Area code` as categorical;
  median-impute + standardise numeric fields; most-frequent-impute + one-hot encode categorical fields.
  All preprocessing is fitted inside a scikit-learn `Pipeline` on training data only.
- **Baseline:** `DummyClassifier(strategy="prior")`.
- **Models:** Logistic Regression (tuned `C`, `class_weight`) and Random Forest (300 trees; tuned depth,
  leaf size, `class_weight`), selected by 5-fold stratified CV on PR-AUC.
- **Imbalance:** no pre-split resampling; unweighted models retained; imbalance handled by threshold choice.
- **Final model:** Random Forest. Operating thresholds are chosen on **training-only out-of-fold
  predictions** and then frozen: cost-optimal `0.2867` (`C_FN=5`, `C_FP=1`) and OOF recall-≥-0.70 `0.42`.
- **Test-set use:** never for preprocessing, model selection or threshold choice; evaluated for the required
  baseline benchmark, the final model, and the post-hoc permutation-importance check.

## Key results (test set; thresholds chosen on training OOF)

| Model / operating point | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|
| Dummy baseline | 0.000 | 0.000 | 0.000 | 0.500 | 0.146 |
| Random Forest @ 0.50 | 1.000 | 0.526 | 0.689 | 0.881 | 0.806 |
| Random Forest @ 0.29 (chosen) | 0.659 | 0.769 | 0.710 | 0.881 | 0.806 |
| Random Forest @ 0.42 (OOF recall target) | 0.911 | 0.654 | 0.761 | 0.881 | 0.806 |

At the chosen threshold the model finds 60 of 78 churners with 31 false alarms. The OOF recall-≥-0.70
threshold gives only 5 false alarms but its test recall is 0.654, below the 0.70 target.

## Notes and caveats

- **Permutation importance is stochastic.** It is computed with `n_repeats=10` and seed 42, so repeated runs
  of this notebook are reproducible; small differences can appear across library versions. The report's
  Figure 12 and importance table were regenerated from the notebook values, so the notebook, `results.json`
  and report are consistent. See `NOTEBOOK_BUILD_PLAN.md`.
- **Thresholds are selected out-of-fold.** Model selection uses CV on the training set; the cost-optimal and
  recall-target thresholds are chosen from training-only out-of-fold predictions, then applied once to test.
- **Cost assumptions are illustrative.** `C_FN=5`, `C_FP=1`; real costs should come from finance and the
  threshold recomputed.
- **Associations, not causation.** Drivers are predictive, not causal; interventions should be A/B tested.
- The dataset path is `/home/v/Zeravia/churn-ml-data.csv` (relative path `../churn-ml-data.csv` from this
  folder), and the report appendix has been updated to match.

## Author

Student: **Vihaan**  ·  Course / Programme: **Machine Learning Internship**  ·  Institution: **Zeravia**
