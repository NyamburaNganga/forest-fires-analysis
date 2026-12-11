Forest Fires Analysis: Predicting Burned Area with Linear and Logistic Regression

Module 3 Independent Project | Moringa School
Author: Christine Nganga | Date: December 2026
Methodology: CRISP-DM | Dataset: UCI Forest Fires

Overview

This project investigates how weather, fire-danger indices, location and calendar variables relate to the area burned by forest fires in the Montesinho natural park (Portugal). It applies two techniques covered in Module 3:

Regression task: Linear Regression, with Ridge and Lasso regularization, to model burned area (hectares), including a log1p transformation of the skewed target.
Classification task: Logistic Regression to classify a fire as low or high burned area, using the median burned area (0.54 ha) as the threshold.
Objectives
Explore and prepare the data, handling duplicates, outliers and the highly skewed burned area.
Fit and compare linear regression models (quadratic, interaction and dummy terms, with and without log1p) and apply Ridge and Lasso.
Build a logistic regression model for low versus high burned area and check its assumptions.
Compare the models and recommend an approach, including its limits.
Repository Contents
File	Description
forest_fires_analysis.ipynb	Full analysis: code, outputs, plots and interpretations for all nine project steps
Forest_Fires_Project_Report.docx	Written academic report with key figures and tables
requirements.txt	Python libraries needed to run the notebook
README.md	This file
Dataset
Source: UCI Machine Learning Repository, created by P. Cortez and A. Morais (University of Minho, 2007).
Size: 517 fire records, 12 predictors and one target (area, in hectares). There are no missing values.
Predictors: map coordinates (X, Y), month, day, four Fire Weather Index components (FFMC, DMC, DC, ISI) and four weather measurements (temp, RH, wind, rain).
The notebook loads the data directly with the ucimlrepo library (fetch_ucirepo(id=162)), so an internet connection is required.
How to Run
Clone or download this repository.
Install the libraries:
pip install -r requirements.txt
Open forest_fires_analysis.ipynb in Jupyter Notebook, JupyterLab or VS Code.
Select Restart Kernel and Run All.
Project Steps

The notebook follows the CRISP-DM structure and the nine required steps:

Business Understanding and Step 1: load the dataset
Step 2: exploratory data analysis and data preparation (duplicates, outliers, log1p target, season and weekend variables, correlations, scatterplots)
Step 3: baseline and extended regression models (quadratic, interaction, dummy and log-transformed terms)
Step 4: diagnostics (R², Adjusted R², AIC, BIC, residual plots, Q-Q plots, Cook's Distance)
Step 5: Ridge and Lasso regularization (coefficients and MSE)
Step 6: binary target creation, class balance and scaling
Step 7: logistic regression (coefficients, accuracy, confusion matrix, precision, recall, F1-score)
Step 8: multicollinearity check (VIF)
Step 9: summative findings, trade-offs, limitations and recommendations
Key Results
Area	Result
Data preparation	4 duplicate records removed (513 fires remain). Skewness of burned area falls from 12.85 to 1.22 after log1p
Linear regression (original area)	R² 0.022 for the baseline model. No term is significant, and the model predicts negative areas
Linear regression (log1p area)	Best balance of fit and simplicity: baseline plus quadratic terms (R² 0.047, Adjusted R² 0.024). Temperature shows a U-shaped association with burned area, with the lowest point near 18.1 °C. Fires in autumn are larger than in summer in the extended models
Ridge and Lasso	Cross-validation selected very strong penalties. Lasso kept 0 of 18 terms and matched the mean predictor (cross-validated MSE 1.954 on the log scale)
Logistic regression	Test accuracy 0.534 (majority-class rate 0.505), precision 0.523, recall 0.667, F1-score 0.586, ROC AUC 0.560. Cross-validated accuracy 0.510
Multicollinearity	Only DC has a high VIF (10.23). Removing it leaves performance unchanged (test accuracy 0.553) and every VIF below 4
Conclusions and Recommendations

Weather, fire-danger indices, location and calendar variables explain very little of the variation in burned area (R² below 0.07), and no model clearly beats a predictor that ignores all variables.

Regression: use the log1p model with quadratic terms to describe how conditions relate to burned area, not to predict exact hectares.
Classification: use logistic regression without DC (13 predictors) as a rough screening aid, together with expert judgement.
Next steps: collect vegetation, elevation, proximity to settlements, ignition cause and response-time data, and test methods suited to many zero values.
Limitations
The only geographic information is the X and Y map coordinates, so vegetation, elevation and proximity to urban areas could not be tested.
The data covers 513 fires from one park, and almost half of the fires have zero burned area.
Test sets are small (103 fires), so small differences in accuracy are within random variation.
Reference

P. Cortez and A. Morais. A Data Mining Approach to Predict Forest Fires using Meteorological Data. In J. Neves, M. F. Santos and J. Machado Eds., New Trends in Artificial Intelligence, Proceedings of the 13th EPIA 2007 - Portuguese Conference on Artificial Intelligence, December, Guimaraes, Portugal, pp. 512-523, 2007. APPIA, ISBN-13 978-989-95618-0-9.
