# INFO648-Final-Mountain
INFO 648 Final Project — CRISP-DM pipeline predicting U.S. census tract population growth for the Mountain Division. K-means clustering, logistic regression, random forest, and a 2020–2030 forecast. Python / scikit-learn.

What We Did
We analyzed census tract data for the Mountain Census Division (Arizona, Colorado, Idaho, Montana, Nevada, New Mexico, Utah, and Wyoming) as data scientists for a fictional U.S. Department of Economic Development. The goal was to predict which neighborhoods are gaining population so the agency can direct federal funding before growth arrives rather than after.
We followed the full CRISP-DM framework across six phases. The core pipeline clusters neighborhoods into types using k-means, attaches that cluster label as an engineered feature, trains two classifiers to predict which tracts gained 10% or more in population from 2010 to 2020, and then applies the frozen pipeline to 2020 data to forecast which tracts are likely to grow through 2030.
What the Code Does
The notebook is organized into six clearly labeled phases:
Phase 1 — Business Understanding: Defines the agency scenario, the target variable (10% population growth cutoff), and the success criterion (test AUC ≥ 0.68, accuracy above the 66% majority-class baseline).
Phase 2 — Data Understanding: Loads the training data, filters to the Mountain division, and explores distributions, class balance, and growth rates by state and settlement type.
Phase 3 — Data Preparation: Drops zero-population and zero-land-area tracts, applies a 100-person minimum population cutoff, converts raw counts to per-tract rates, builds the growth target, and performs a stratified 75/25 train/test split before any fitting.
Phase 4 — Modeling: Scales numeric features and fits k-means (k=4) on training data only, interprets the four cluster types via centroid inverse-transform, adds the cluster label as a categorical feature, and trains logistic regression and random forest classifiers.
Phase 5 — Evaluation: Reports confusion matrix, accuracy, precision, recall, ROC curve, and AUC for both models. Includes feature importance for the random forest and an ablation comparing each model with and without the cluster feature.
Phase 6 — Deployment: Applies the frozen scaler, k-means, and best model to the 2020 forecast file to predict 2020–2030 growth, summarized by state.
How to Run It

Open INFO648_Final_Project_Mountain.ipynb in Google Colab or Jupyter
Upload student_tracts_raw.csv and forecast_tracts_2020.csv to your session storage
Run all cells top to bottom using Restart and Run All
The notebook uses random_state=42 throughout — results are fully reproducible

AI Assistance
Claude (Anthropic) was used as a coding aid. Cells where AI assistance was used are annotated directly in the notebook with a comment indicating what it helped with. All code was reviewed, understood, and verified before inclusion.
