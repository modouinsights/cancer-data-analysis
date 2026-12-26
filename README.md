# Cancer Data Analysis Using Python

## Project Overview
This project analyses breast cancer data to explore patterns and classify tumours as benign or malignant.

## Objectives
1. Acquire and understand a reliable cancer dataset.
2. Clean and preprocess the data.
3. Perform exploratory and statistical analysis.
4. Develop and evaluate two machine learning models.
5. Interpret and present the findings.

## Dataset
Breast Cancer Wisconsin (Diagnostic), downloaded from Kaggle and originally from the UCI Machine Learning Repository.
- 569 observations and 33 original columns
- 30 numerical features
- Target: diagnosis (357 benign, 212 malignant)

## Results (114 test cases, malignant class)
| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Logistic Regression | 96.5% | 97.5% | 92.9% | 95.1% |
| Random Forest | 97.4% | 100% | 92.9% | 96.3% |

## Limitations
Small, older dataset; tested on a single split; not validated on local patients. Not for clinical use.

## How to Run
1. Open `Group2_Cancer_Analysis.ipynb` in Google Colab.
2. Select Runtime → Run all.
3. Upload `data.csv` when prompted.

## Technologies
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Scikit-learn, Google Colab

## Project Status
Analysis and modelling complete. Report and presentation in progress.

## Group
Group 2, University of The Gambia, Data Engineering
