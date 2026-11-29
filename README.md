# Digital World Solution Online - AI Developer Work Samples

Two data analysis and machine learning tasks: preprocessing a heart disease indicators dataset, and classifying nutrient components with logistic regression and an MLP.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

## Overview

Work samples from a part-time AI developer role at Digital World Solution Online (2023). Each folder contains the task statement and the delivered work.

## What's inside

### Data Preprocessing on Indicators of Heart Disease

Exploratory preprocessing of the *Personal Key Indicators of Heart Disease* dataset (2020, 319,795 records, 18 columns) with pandas.

- Loading and inspecting the data
- Normalising age categories and deriving an estimated age
- Encoding categorical columns (`Sex`, `PhysicalActivity`) with mapping dictionaries
- Group-level statistics by heart disease status
- A small `Visualization` class for histograms and bar plots

### Logistic Regression and MLP on Nutrition Dataset

Binary classification on the vitamins section of the Australian Food Composition Database (nutrient details): predicting whether a component is a core component from the component name and its limit of reporting per 100 g. Delivered as a written report.

- Point-biserial correlation analysis of inputs against the target
- One-hot encoding, handling of range values and mean imputation
- 80/20 train-test split
- Logistic regression (scikit-learn) and an MLP (TensorFlow/Keras, two hidden layers of 100 ReLU units, sigmoid output, binary cross-entropy, Adam)
- Classification reports and confusion matrices for both models

## Tech stack

Python · Jupyter · pandas · NumPy · Matplotlib · scikit-learn · TensorFlow/Keras

## Getting started

The heart disease notebook imports `pandas`, `numpy` and `matplotlib`:

```bash
pip install pandas numpy matplotlib jupyter
cd "Data Preprocessing on Indicators of Heart Disease"
jupyter notebook "Data Handling.ipynb"
```

## Project structure

```
├── Data Preprocessing on Indicators of Heart Disease/
│   ├── Data Handling.ipynb
│   ├── Data Handling.py
│   ├── Problem Statement.txt
│   ├── heart_2020_cleaned.csv
│   └── Personal Key Indicators of Heart Disease.zip
└── Logistic Regression and MLP on nutrition dataset/
    ├── Problem Statement.jpeg
    ├── Rel_2_Nutrient_details.xlsx
    ├── Report.pdf / Report.docx
    └── ML Assignment 2023-2.pdf
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
