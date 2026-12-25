# Comparative Analysis of Machine Learning Models for Early and Final Student Performance Prediction Using the OULA Dataset

Working research paper / manuscript by **Rahul Chopra** and **Prakhar Chaturvedi** (Department of Computer Science, Amity University, Jaipur, India).

📄 **Read the Paper:** [OULAD_Student_Performance_Paper.pdf](./OULAD_Student_Performance_Paper.pdf)

## Overview
- **Dataset:** Open University Learning Analytics Dataset (OULAD) — **32,593** student records across 7 modules (2014–2015) containing demographic information, VLE clickstream logs, and assessment records.
- **Target Classes:** Distinction (3,024), Pass (12,361), Fail (7,052), and Withdrawn (10,156).
- **Methodology:** Unified feature engineering pipeline combining demographics, engagement metrics (clicks, active days), and assessment scores (mean, weighted, zero-score submissions), evaluated with an 80:20 stratified train-test split.

## Key Results

### Experiment 1: Early At-Risk Prediction (Binary Classification)
| Model | Accuracy |
| :--- | :---: |
| Logistic Regression | 90.58% |
| **Random Forest** | **94.19%** |

### Experiment 2: Final Performance Classification (4-Class)
| Model | Accuracy |
| :--- | :---: |
| Logistic Regression | 79.69% |
| K-Nearest Neighbors (KNN) | 80.98% |
| Decision Tree | 83.59% |
| **Random Forest** | **87.47%** |

## Notes
- This repository hosts a working manuscript draft (not a peer-reviewed publication).
- Do not upload raw OULAD CSVs if large; obtain the dataset directly from the official Open University Learning Analytics Dataset (OULAD) release.
```[cite: 46, 51, 53, 54, 55, 57]

Click **Commit changes...** → **Commit changes**, and the PDF link will open your paper directly on GitHub.