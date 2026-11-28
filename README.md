# Phishing Website Detector Using Machine Learning

A Python-based machine learning pipeline that classifies websites as **Phishing** or **Legitimate** using 30 URL and security features from the UCI Phishing Websites dataset (ID 327).

## Project Overview
- **Algorithm:** Random Forest Classifier (`n_estimators=100`, `random_state=42`)
- **Dataset:** UCI Phishing Websites Dataset (11,055 websites: 6,157 Legitimate, 4,898 Phishing)
- **Train/Test Split:** 80% Training (8,844) / 20% Testing (2,211)
- **Tools:** Python 3.13, Jupyter Notebook, scikit-learn, pandas, matplotlib, ucimlrepo

## Model Performance
- **Test Accuracy:** **96.70%** **i aimed 95% BTW lol**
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
### 1. Check Python (3.13+ required)
Open **Command Prompt** (Windows) or **Terminal** (macOS) and check your version:
```bash
python --version    # Windows
python3 --version   # macOS
```
If you don't have Python 3.13+, download it from [python.org/downloads](https://www.python.org/downloads/) (on Windows, tick **"Add python.exe to PATH"** during installation).

### 2. Download the project and open the folder
Download or clone this repository, then navigate into the project folder in your terminal:
```bash
cd phishing-website-detector
```

### 3. Create and activate a virtual environment
```bash
# Create the environment
python -m venv phishing-env       # Windows
python3 -m venv phishing-env      # macOS

# Activate it
phishing-env\Scripts\activate     # Windows
source phishing-env/bin/activate  # macOS
```
You should see `(phishing-env)` at the start of your terminal prompt.

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Launch and run the notebook
```bash
jupyter notebook
```
1. Open the browser tab that launches (or copy the `http://localhost:8888/...` link with the token from your terminal).
2. Click **`phishing_detector.ipynb`**.
3. Run cells one by one using **`Shift + Enter`**, or click **Kernel → Restart Kernel and Run All Cells** to execute the full pipeline.

---

## Files in This Repository
- `phishing_detector.ipynb` — Complete ML pipeline (data loading, exploration, training, evaluation, and risk prediction function)
- `requirements.txt` — Required Python libraries
- `class_distribution.png`, `confusion_matrix.png`, `feature_importance.png` — Saved result charts

## License
This project is licensed under the MIT License
