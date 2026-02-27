# Cross-Validated Decision Tree Classification (R)

## Project Overview

This project develops a binary classification model using Decision Trees to predict outcomes from structured tabular data. The workflow emphasizes reproducibility, validation discipline, and interpretable modeling.

## Methodology

- Data cleaning and feature engineering
- Log transformation of skewed numeric features
- High-cardinality categorical reduction (Top 5% grouping)
- Stratified 80–20 train-test split
- Balanced class priors
- Custom F1-score (minority class) optimization
- 5-fold cross-validation for hyperparameter (cp) tuning

## Model Performance

- Accuracy: ~89%
- Balanced Accuracy: ~90%
- Strong recall for minority class
- Stable performance across folds

## Computational Efficiency

- Cross-validation time ≈ 1–2 seconds
- Final training time < 0.1 seconds
- Model size ≈ 0.18 MB

## Repository Structure

- `Cross-Validated-Decision-Tree-Classification.Rmd` – Full analysis
- `Cross-Validated-Decision-Tree-Classification.html` – Rendered report
- `model_script.R` – Clean reproducible script (optional)
- `data/` – Dataset (if permitted for sharing)

## Reproducibility

Developed in R using:
- caret
- rpart
- rpart.plot

To reproduce:
1. Place dataset inside project directory (or data/ folder)
2. Open Rmd file in RStudio
3. Click Knit to generate HTML output