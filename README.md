# Machine Learning Projects

A collection of notebook experiments covering supervised learning tasks with real-world datasets.

## Overview

This repository groups four standalone Jupyter notebooks for water potability classification, insurance charge regression, stroke prediction, and SMS spam detection. Each notebook works with its corresponding CSV dataset.

## Projects

| Directory | Notebook | Task |
|---|---|---|
| `KNN Classifier` | `Water_Potability_KNN.ipynb` | Water potability classification |
| `Linear Regression` | `medical_charges_linear_regression.ipynb` | Medical insurance charge regression |
| `Logistic Regression` | `Stroke_Prediction_Logistic_Regression.ipynb` | Stroke prediction |
| `Naive Bayes Classifier` | `sms_spam_detection_naive_bayes.ipynb` | SMS spam classification |

## Tech Stack

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Workflow

Each directory contains an independent notebook and its dataset; open a notebook and run its cells in order.

```mermaid
flowchart LR
    A[CSV dataset] --> B[Notebook exploration and preparation]
    B --> C[Model for the notebook task]
    C --> D[Predictions and analysis]
```

## Project Structure

```text
.
├── KNN Classifier/
│   ├── Water_Potability_KNN.ipynb
│   └── water_potability.csv
├── Linear Regression/
│   ├── medical_charges_linear_regression.ipynb
│   └── insurance.csv
├── Logistic Regression/
│   ├── Stroke_Prediction_Logistic_Regression.ipynb
│   └── healthcare-dataset-stroke-data.csv
└── Naive Bayes Classifier/
    ├── sms_spam_detection_naive_bayes.ipynb
    └── spam.csv
```

## Installation and Execution

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Open one of the notebooks in its directory and execute its cells. The CSV datasets are included alongside the notebooks.

## Author

**Gireesh Sadanand Patgar** · [GitHub](https://github.com/gireeshpatgar17)
