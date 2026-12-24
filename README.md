# ANRF AISEHack 2.0 - Polymer Property Prediction

## Team Information

**Team Name:** Susegad Coderz

**Competition:** ANRF AISEHack 2.0 - Polymer Property Prediction

---

## Project Overview

This repository contains the complete implementation of Team **Susegad Coderz**'s solution for the **ANRF AISEHack 2.0 - Polymer Property Prediction** challenge. It includes the Kaggle notebooks, machine learning pipeline, feature engineering techniques, ensemble models, and supporting files used for our Round 1 submissions.

---

## Approach

Our solution combines advanced molecular feature engineering with ensemble machine learning models to achieve high prediction accuracy for polymer properties.

### Feature Engineering

- RDKit molecular descriptors
- Multi-radius Morgan fingerprints (Radius = 2, 3, and 4 with count encoding)
- MACCS molecular keys

### Feature Selection

- Per-target feature selection using LightGBM feature importance

### Models Used

- LightGBM
- XGBoost
- CatBoost
- Ridge Regression

### Ensemble Strategy

- Non-Negative Least Squares (NNLS) stacking
- GroupKFold based on canonical SMILES to prevent data leakage
- Cross-target feature engineering for improved predictive performance

### Optimization

- High TOP-K feature selection
- Multiple random seeds
- Large number of estimators
- Extensive hyperparameter tuning for improved leaderboard performance

---

## Repository Structure

```
README.md
requirements.txt
code-15.ipynb
code-19.ipynb
```

---

## Dataset

This project uses the dataset provided as part of the **ANRF AISEHack 2.0 - Polymer Property Prediction** competition.

The notebooks are designed to run using the competition dataset, which should be available in the notebook environment before execution.

---

## How to Run

1. Open either `code-15.ipynb` or `code-19.ipynb` in Kaggle.
2. Ensure the competition dataset is attached to the notebook.
3. Run all notebook cells in sequence.
4. The notebook will:
   - Preprocess the data
   - Generate molecular descriptors and fingerprints
   - Train the machine learning models
   - Build the ensemble
   - Generate predictions
5. The final prediction file will be saved as `submission.csv`.

---

## Libraries Used

- NumPy
- Pandas
- RDKit
- Scikit-learn
- SciPy
- LightGBM
- XGBoost
- CatBoost

---

## Objective

Develop a robust machine learning pipeline capable of accurately predicting polymer properties (**Tg** and **Egc**) using advanced feature engineering, ensemble learning, and optimized model training to maximize prediction performance on the competition leaderboard.
