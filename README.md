# Explainable AI (XAI) – Student Performance Prediction

## Project Overview
This project applies Explainable Artificial Intelligence (XAI) to a student performance prediction task (pass/fail). A machine learning model (Random Forest) is trained on student demographic and academic data, and two explanation methods are used:

- SHAP: explains why the model made a prediction (feature importance)
- DiCE: shows how a prediction can be changed using counterfactuals

The goal is to understand model decisions and generate actionable insights for educational use.

## Dataset
Student Performance dataset containing:
age, study time, absences, parental education, previous failures, and other social/academic features.

Target:
- Pass / Fail classification

## Methods
Model:
- Random Forest Classifier
- One-hot encoding for categorical variables
- Train/test split

Explainability:
- SHAP (feature attribution for global + local explanations)
- DiCE (counterfactual explanations for minimal changes to flip prediction)

## Key Findings
- Previous academic failures is the most important predictor of student performance
- SHAP explains why students are predicted to fail or pass
- DiCE shows that reducing failures can change predictions
- Both methods provide complementary explanations (why + how)

## How to Run

Install dependencies:
pip install shap dice-ml scikit-learn pandas matplotlib numpy

Run notebook:
Open xai_project.ipynb in Google Colab and run all cells

OR locally:
jupyter notebook xai_project.ipynb

## Files
- xai_project.ipynb → main code notebook
- report.pdf → written report

## Author
Alizeh Ahsan – S1103751

## Note
Counterfactual explanations are hypothetical and do not represent real-world guaranteed changes. They are used for interpretability only.
