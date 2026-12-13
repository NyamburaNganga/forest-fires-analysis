# Forest Fires Analysis: Predicting Burned Area

**Linear and Logistic Regression on the UCI Forest Fires dataset (CRISP-DM)**

Module 3 Independent Project | Moringa School | Christine Nganga | December 2026

## Summary

This project examines how weather, fire-danger indices, location and calendar variables relate to the area burned by forest fires in Montesinho natural park, Portugal. It has two tasks:

- **Regression:** Linear Regression, Ridge and Lasso to model burned area (hectares), with a `log1p` transformation for the skewed target.
- **Classification:** Logistic Regression to label a fire as low or high burned area, using the median (0.54 ha) as the threshold.

**Main finding:** the available variables explain very little of the variation in burned area (R² below 0.07), and no model clearly beats a predictor that ignores all variables.

## Repository Contents

| File | Purpose |
|---|---|
| `forest_fires_analysis.ipynb` | Complete analysis: code, outputs, plots and interpretations (all nine steps) |
| `Forest_Fires_Project_Report.docx` | Written report with key figures and tables |
| `requirements.txt` | Python libraries needed |

## Quick Start

1. Clone or download this repository.
2. Run `pip install -r requirements.txt`.
3. Open `forest_fires_analysis.ipynb` and choose **Restart Kernel and Run All**.

The data is loaded with `ucimlrepo` (`fetch_ucirepo(id=162)`), so an internet connection is needed.

## Dataset

517 fire records, 12 predictors and one target (`area`, hectares), with no missing values. Predictors are map coordinates (`X`, `Y`), `month`, `day`, four Fire Weather Index components (`FFMC`, `DMC`, `DC`, `ISI`) and four weather measurements (`temp`, `RH`, `wind`, `rain`). Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/162/forest+fires), created by Cortez and Morais (2007).

## Method

The notebook follows CRISP-DM and the nine required steps: data loading, EDA and preparation, regression models, diagnostics (R², Adjusted R², AIC, BIC, residuals, Q-Q plots, Cook's Distance), Ridge and Lasso, binary target creation, logistic regression, VIF check, and final recommendations.

## Key Results

| Area | Result |
|---|---|
| Data preparation | 4 duplicates removed (513 fires remain). Skewness falls from 12.85 to 1.22 after `log1p` |
| Linear regression, original area | R² 0.022. No significant terms, and negative predicted areas |
| Linear regression, `log1p` area | Best model: baseline plus quadratic terms (R² 0.047, Adjusted R² 0.024). Temperature has a U-shaped link to burned area, lowest near 18.1 °C. Autumn fires are larger than summer fires |
| Ridge and Lasso | Lasso kept 0 of 18 terms. Cross-validated MSE equals the mean predictor (1.954, log scale) |
| Logistic regression | Test accuracy 0.534 (baseline 0.505), recall 0.667, F1-score 0.586, ROC AUC 0.560 |
| Multicollinearity | Only `DC` has a high VIF (10.23). Dropping it keeps performance (test accuracy 0.553) and all VIFs fall below 4 |

## Recommendations

- **Regression:** use the `log1p` model with quadratic terms to describe relationships, not to predict exact hectares.
- **Classification:** use logistic regression without `DC` as a rough screening aid, alongside expert judgement.
- **Next steps:** add vegetation, elevation, proximity to settlements, ignition cause and response-time data.

## Limitations

- Location is limited to X and Y map coordinates, so other geographic factors could not be tested.
- Only 513 fires from one park, and almost half have zero burned area.
- The test set is small (103 fires), so small accuracy differences may be random.

## Reference

P. Cortez and A. Morais (2007). A Data Mining Approach to Predict Forest Fires using Meteorological Data. *New Trends in Artificial Intelligence*, Proceedings of the 13th EPIA 2007, Guimaraes, Portugal, pp. 512-523. APPIA.
