# Career Switch Prediction using Machine Learning

This project is an **AI/ML pipeline** for predicting whether individuals are likely to switch careers, using classification models such as **Logistic Regression**, **Random Forest**, and a **Neural Network (MLPClassifier)**.  

It is built in **Python (scikit-learn, pandas, numpy, matplotlib)** and designed to run in **Google Colab** for easy dataset upload, training, and evaluation.

---

## 🚀 Features
- **Exploratory Data Analysis (EDA):**
  - Detects missing values and provides summary statistics.
  - Automatically identifies the target column.
- **Preprocessing Pipeline:**
  - Handles numeric and categorical features.
  - Encodes target labels (yes/no, binary, or categorical).
  - Imputes missing values and scales numeric features.
- **Model Training:**
  - Logistic Regression
  - Random Forest
  - Neural Network (MLPClassifier)
- **Evaluation Metrics:**
  - Accuracy, Precision, Recall, F1-score, AUC
  - Confusion Matrix plots
  - ROC Curve comparison
- **Model & Results Export:**
  - Saves trained models (`.joblib`)
  - Saves model comparison summary (`model_comparison_summary.csv`)

---

## 📂 Project Structure

```bash
├── Career_Switch_Prediction.ipynb   # Main Colab notebook
├── model_comparison_summary.csv     # Exported evaluation summary
├── saved_models/                    # Directory of trained models
│   ├── LogisticRegression.joblib
│   ├── RandomForest.joblib
│   └── NeuralNet.joblib
└── README.md                        # Project documentation