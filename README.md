# Water Quality Prediction and Analysis

## Overview

A machine learning classification project to predict water potability from physicochemical water quality measurements. This major project was completed as part of the **AICTE – Edunet Foundation Internship** under **VOIS and Vodafone Foundation's VOIS for Tech University Engagement Program** on Artificial Intelligence & Machine Learning (**VOIS AICTE Batch 2, 2026–2027**).

---

## About the Dataset

The dataset ([`water_potability.csv`](water_potability.csv)) contains **3,276 water samples** with **9 physicochemical input features** and a binary target label (`Potability`):

| Feature | Description | Missing Values |
| --- | --- | --- |
| `ph` | pH level of water | 491 (14.99%) |
| `Hardness` | Capacity of water to precipitate soap (mg/L) | 0 (0.00%) |
| `Solids` | Total dissolved solids (ppm) | 0 (0.00%) |
| `Chloramines` | Amount of chloramines (ppm) | 0 (0.00%) |
| `Sulfate` | Amount of sulfates dissolved (mg/L) | 781 (23.84%) |
| `Conductivity` | Electrical conductivity of water (μS/cm) | 0 (0.00%) |
| `Organic_carbon` | Amount of organic carbon (ppm) | 0 (0.00%) |
| `Trihalomethanes` | Amount of trihalomethanes (μg/L) | 162 (4.95%) |
| `Turbidity` | Measure of light-emitting property of water (NTU) | 0 (0.00%) |
| `Potability` | Target label (`0` = Non-potable, `1` = Potable) | 0 (0.00%) |

- **Total rows:** 3,276 | **Duplicate rows:** 0 | **Total missing values:** 1,434
- **Class distribution:**
  - `0` (Non-potable): **1,998 samples (60.99%)**
  - `1` (Potable): **1,278 samples (39.01%)**

---

## Problem Statement & Why This Matters

Water quality depends on multiple measurable chemical and physical properties interacting together, and raw spreadsheets do not immediately show how those measurements relate to potability or how well different classifiers perform. Missing values (`ph`, `Sulfate`, `Trihalomethanes`) and uneven class counts make raw data challenging to model directly.

Building a structured ML screening workflow helps demonstrate how to:
- Explore water quality distributions, correlations, and class imbalance.
- Handle missing values cleanly without leaking test-set statistics into training.
- Compare multiple classification algorithms using accuracy, precision, recall, F1-score, and confusion matrices.
- Understand why data-driven model predictions are only preliminary screening aids and **cannot replace official laboratory water testing**.

---

## Methodology & Workflow

1. **Data Exploration & Cleaning:** Inspected dataset shape, summary statistics, missing values (1,434 across 3 columns), duplicates (0), class distribution, and potential IQR outliers.
2. **Visualization:** Plotted potability class balance, feature distributions, correlation heatmaps, and comparisons across potable vs. non-potable samples.
3. **Train-Test Split & Leakage-Free Preprocessing:** Split the data 80/20 into **2,620 training** and **656 test** samples, then built `scikit-learn` pipelines using training-fit **median imputation** (`SimpleImputer(strategy="median")`) and **standard scaling** (`StandardScaler`).
4. **Model Training & Evaluation:** Trained and evaluated **Logistic Regression**, **Decision Tree**, and **Random Forest** classifiers, inspected feature importances, ran a sample water reading prediction test, and exported the trained `.pkl` models.

---

## Model Performance Comparison

Evaluated on the held-out test set (656 samples):

| Model | Accuracy | Precision | Recall | F1-Score |
| --- | ---: | ---: | ---: | ---: |
| **Random Forest** | **0.6631** | **0.6446** | 0.3047 | 0.4138 |
| **Decision Tree** | 0.5960 | 0.4813 | **0.4531** | **0.4668** |
| **Logistic Regression** | 0.6098 | 0.0000 | 0.0000 | 0.0000 |

- **Random Forest** achieved the highest overall accuracy (**66.31%**) and precision (**64.46%**).
- **Decision Tree** achieved the highest recall (**45.31%**) and F1-score (**46.68%**).
- **Logistic Regression** predicted the majority class (`0`), yielding 0.0000 precision/recall/F1-score on the positive (`1`) class due to non-linear relationships and class imbalance.

### Top Feature Importances (Random Forest)

| Rank | Feature | Random Forest | Decision Tree |
| --- | --- | ---: | ---: |
| 1 | `ph` | 0.1295 | 0.1370 |
| 2 | `Sulfate` | 0.1283 | 0.1366 |
| 3 | `Hardness` | 0.1215 | 0.1169 |
| 4 | `Chloramines` | 0.1156 | 0.1256 |
| 5 | `Solids` | 0.1123 | 0.1370 |

---

## Repository Structure

```text
├── Water_Quality_Prediction.ipynb   # Full EDA, preprocessing, training, evaluation, and sample prediction notebook
├── water_potability.csv             # Water quality dataset (3,276 samples, 10 columns)
├── random_forest_model.pkl          # Trained Random Forest pipeline/model
├── decision_tree_model.pkl          # Trained Decision Tree pipeline/model
├── logistic_regression_model.pkl    # Trained Logistic Regression pipeline/model
├── .gitignore                       # Excludes report/presentation documents and temporary notebook caches
└── README.md                        # Project documentation
```

---

## Limitations & Disclaimer

- **Dataset Limitations:** With 3,276 samples, substantial missingness in `Sulfate` (23.84%) and `ph` (14.99%), and moderate class imbalance (~61% non-potable vs. ~39% potable), model recall on potable samples remains limited. Additionally, the dataset lacks microbiological, viral, heavy-metal, and regional regulatory threshold context.
- **Safety Disclaimer:** Machine learning predictions from this project are strictly for **educational and preliminary analytical purposes**. They do **not** constitute proof of drinking water safety and must **never** replace certified laboratory testing or official public health standards.

---

## Student & Submission Details

- **Name:** Jay Jitendra Thakkar
- **AICTE Student ID:** `STU6206a1205c78c1644601632`
- **Internship ID:** `INTERNSHIP_17913747656ac635adf3591`
- **Email:** `coderjt25@gmail.com`
- **Institution:** New L J Institute of Engineering and Technology, Ahmedabad, Gujarat
- **GitHub:** [@Coder-Jay00](https://github.com/Coder-Jay00)
