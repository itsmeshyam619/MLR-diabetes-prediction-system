# Diabetes Prediction Project

This repository contains the files for the Diabetes Prediction project — an end-to-end notebook that cleans a diabetes dataset, performs exploratory data analysis, scales features, and trains a Logistic Regression model to predict whether a patient has diabetes.

## Included files
- `diabetes_classification.ipynb` — Jupyter notebook with EDA, preprocessing, model training and evaluation.
- `diabetes1.csv` — Dataset used for training and evaluation.
- `requirements.txt` — Python packages required to run the notebook.
- `.gitignore` — standard ignores for Python and Jupyter.

## Summary
- Problem: Binary classification to predict diabetes (Outcome = 0 or 1) from clinical measurements.
- Approach: Data cleaning (median imputation for zero-valued corrupt entries), MinMax scaling, Logistic Regression with an 80/20 train/test split.
- Evaluation: Confusion matrix, accuracy, precision, recall, and classification report.

## How to run
1. Create and activate a Python environment (recommended):

```powershell
python -m venv venv; .\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Open the notebook in Jupyter or VS Code and run the cells (start from cell 1). The notebook expects `diabetes1.csv` in the same folder.

## Skills demonstrated
- Python, pandas, NumPy
- Data cleaning and preprocessing
- Data visualization with Matplotlib & Seaborn
- Feature scaling with scikit-learn
- Logistic Regression, model evaluation

## Next steps / suggestions
- Add unit tests or a small Python script to run the training automatically.
- Add model serialization (joblib/pickle) and a small demo script to run predictions.
- Optionally create a minimal web demo (Flask/FastAPI) to serve the model.

---
Generated and added to `diabetes-prediction` folder.