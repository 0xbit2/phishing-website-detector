# Phishing Website Detector Using Machine Learning

A Python-based machine learning pipeline that classifies websites as **Phishing** or **Legitimate** using 30 URL and security features from the UCI Phishing Websites dataset (ID 327).

## Project Overview
- **Algorithm:** Random Forest Classifier (`n_estimators=100`, `random_state=42`)
- **Dataset:** UCI Phishing Websites Dataset (11,055 websites: 6,157 Legitimate, 4,898 Phishing)
- **Train/Test Split:** 80% Training (8,844) / 20% Testing (2,211)
- **Tools:** Python 3.13, Jupyter Notebook, scikit-learn, pandas, matplotlib, ucimlrepo

## Model Performance
- **Test Accuracy:** **96.70%**
- **Phishing (Class 0):** Precision `0.97` | Recall `0.95` | F1-Score `0.96`
- **Legitimate (Class 1):** Precision `0.96` | Recall `0.98` | F1-Score `0.97`

### Top 5 Predictive Features
1. `sslfinal_state` (0.326)
2. `url_of_anchor` (0.246)
3. `web_traffic` (0.070)
4. `having_sub_domain` (0.065)
5. `links_in_tags` (0.043)

## Visualisations

### Class Distribution
![Class Distribution](class_distribution.png)

### Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

### Top 10 Feature Importances
![Feature Importance](feature_importance.png)

## How to Run Locally
1. Clone or download this repository.
2. Create and activate a Python 3.13 virtual environment:
   ```bash
   python -m venv phishing-env
   phishing-env\Scripts\activate   # Windows
   source phishing-env/bin/activate # macOS/Linux
