# Data Science Blog Project — Health Dataset

## Motivation

This project explores a healthcare dataset from the Centers for Medicare & Medicaid Services (CMS) to uncover insights and build a simple predictive model.
The goal is to follow the **CRISP-DM** process and communicate findings in a concise, accessible way.

## CRISP-DM Plan

1. **Business Understanding:** Define 3–5 questions to explore.
2. **Data Understanding:** Load and visualize the dataset.
3. **Data Preparation:** Handle missing data and clean features.
4. **Modeling:** Train and evaluate a scikit-learn model.
5. **Evaluation:** Report performance and interpret results.
6. **Deployment Scenario:** Show a real-world use case for predictions.

## Repository Structure

```
├─ data/
│  ├─ raw/           # Original dataset (ignored by Git)
│  ├─ interim/       # Cleaned/processed data
├─ notebooks/
│  └─ 01_health_project.ipynb
├─ src/              # Helper scripts (e.g., preprocess.py, model.py)
├─ reports/
│  ├─ figures/       # Visuals for the blog
├─ requirements.txt
└─ README.md
```

## Environment

Python 3.x
Required libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Deliverables

* Jupyter Notebook with code and analysis
* Short blog post (200–500 words) explaining results in simple terms

## Acknowledgments

Dataset source: Centers for Medicare & Medicaid Services (CMS)
Course: Udacity Introduction to Data Science and Supervised Machine Learning

