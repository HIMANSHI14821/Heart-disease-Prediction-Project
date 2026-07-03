#  Heart Disease Prediction — ML Project

A complete machine learning pipeline that predicts whether a patient is
likely to have heart disease .

## 📌 Overview

- **Problem**: Binary classification — predict presence of heart disease from patient health data
- **Dataset**: [Heart Disease UCI](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data) (Kaggle)
- **Models**: Logistic Regression, Decision Tree
- **Pipeline**: Data cleaning → feature scaling → training → evaluation → visualization

## 📂 Project Structure

```
heart-disease-prediction/
├── data/                    # place heart.csv here (not committed)
├── outputs/                 # generated plots + report (created on run)
├── src/
│   ├── data_preprocessing.py   # load + clean data
│   ├── model.py                 # feature scaling + model training
│   └── evaluate.py              # metrics + confusion matrix + ROC curve
├── main.py                  # runs the full pipeline
├── requirements.txt
└── README.md
```

## 🚀 How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/heart-disease-prediction.git
   cd heart-disease-prediction
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get the dataset**
   Download `heart.csv` from [Kaggle](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)
   and place it inside the `data/` folder.

4. **Run the pipeline**
   ```bash
   python main.py
   ```

5. **Check results** in the `outputs/` folder:
   - `confusion_matrices.png`
   - `roc_curve.png`
   - `summary_report.txt`

> If `data/heart.csv` isn't found, the script automatically uses
> synthetic sample data so the pipeline still runs end-to-end for demo purposes.

## 📊 Results

| Model | Accuracy | Precision | Recall | F1-score | ROC AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.842 | 0.841 | 0.882 | 0.861 | 0.903 |
| Decision Tree | 0.783 | 0.804 | 0.804 | 0.804 | 0.858 |

*(These are from a sample run on the Kaggle Heart Disease UCI dataset — re-run `main.py` to regenerate for your own submission)*

## 🛠️ Tech Stack

- Python
- pandas, numpy — data handling
- scikit-learn — modeling & evaluation
- matplotlib, seaborn — visualization

## 🔮 Future Improvements

- Add Random Forest / XGBoost models
- Hyperparameter tuning with GridSearchCV
- Cross-validation instead of a single train/test split
- Deploy as a Streamlit web app for live predictions

## 📄 License

This project is for educational/internship purposes.
