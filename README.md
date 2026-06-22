# ❤️ Heart Disease Prediction Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?style=flat-square&logo=scikit-learn)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare%20AI-red?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

A machine learning project that predicts the **presence or absence of heart disease** in patients based on clinical and diagnostic attributes. This model supports early risk detection and can assist healthcare professionals in making faster, data-informed decisions.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Technologies Used](#-technologies-used)
- [Model Performance](#-model-performance)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Key Findings](#-key-findings)
- [Future Improvements](#-future-improvements)
- [Disclaimer](#️-disclaimer)
- [Author](#-author)

---

## 🔍 Overview

Heart disease is the **leading cause of death globally**, accounting for over 17 million deaths per year. Early and accurate detection is critical for timely intervention and improved patient outcomes. This project applies supervised machine learning to clinical patient data to build a **binary classifier** that predicts whether a patient has heart disease — empowering early-stage screening and risk assessment.

---

## 🎯 Problem Statement

Given a patient's clinical measurements and diagnostic test results, the goal is to:

- Predict whether a patient has heart disease — **Positive (1)** or **Negative (0)**
- Identify the most clinically significant predictors of heart disease
- Build a reliable, high-recall model that minimizes missed diagnoses (false negatives)

> This is a **binary classification problem** with high real-world stakes — a missed positive (false negative) can be life-threatening.

---

## 📊 Dataset

The dataset (`heart_disease_dataset.csv`) is included directly in this repository. It is based on the widely studied **Cleveland Heart Disease Dataset**.

| Feature | Type | Description |
|---|---|---|
| `age` | Numerical | Age of the patient (in years) |
| `sex` | Categorical | Sex — 1 = Male, 0 = Female |
| `cp` | Categorical | Chest pain type (0–3) |
| `trestbps` | Numerical | Resting blood pressure (mm Hg) |
| `chol` | Numerical | Serum cholesterol (mg/dl) |
| `fbs` | Categorical | Fasting blood sugar > 120 mg/dl (1 = True, 0 = False) |
| `restecg` | Categorical | Resting electrocardiographic results (0–2) |
| `thalach` | Numerical | Maximum heart rate achieved |
| `exang` | Categorical | Exercise-induced angina (1 = Yes, 0 = No) |
| `oldpeak` | Numerical | ST depression induced by exercise relative to rest |
| `slope` | Categorical | Slope of the peak exercise ST segment (0–2) |
| `ca` | Numerical | Number of major vessels colored by fluoroscopy (0–3) |
| `thal` | Categorical | Thalassemia type (0 = Normal, 1 = Fixed Defect, 2 = Reversible Defect) |
| `target` | Categorical | **Target** — 1 = Heart Disease Present, 0 = Absent |

> The dataset contains **303 patient records** with **13 clinical features**.

---

## 🔄 Project Workflow

```
Data Loading → Exploratory Data Analysis → Data Preprocessing
    → Feature Analysis → Model Training → Evaluation → Conclusion
```

1. **Data Loading & EDA** — Distribution analysis, class balance check, and feature correlation study
2. **Data Preprocessing** — Handling missing values, encoding categorical variables, feature scaling
3. **Feature Analysis** — Correlation heatmap, pair plots, and identifying most predictive clinical features
4. **Model Training** — Training and comparing multiple classification algorithms
5. **Model Evaluation** — Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix
6. **Conclusion** — Selecting the best-performing model with focus on clinical reliability

---

## 🛠 Technologies Used

| Tool / Library | Purpose |
|---|---|
| **Python 3.8+** | Core programming language |
| **Jupyter Notebook** | Interactive development environment |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib / Seaborn** | Data visualization and correlation heatmaps |
| **Scikit-learn** | ML models, preprocessing, and evaluation metrics |

---

## 📈 Model Performance

The model was evaluated using classification metrics, with particular emphasis on **Recall** to minimize missed diagnoses:

| Metric | Score |
|---|---|
| **Accuracy** | ~85%+ |
| **Precision** | High |
| **Recall** | High |
| **F1-Score** | High |
| **ROC-AUC** | ~0.90+ |

> *Exact values can be found in the notebook output cells.*

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8+ installed.

### 1. Clone the Repository

```bash
git clone https://github.com/AliRaza-Dev678/Heart_Disease_Prediction_Model.git
cd Heart_Disease_Prediction_Model
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Run the Notebook

The dataset is already included — no additional download needed.

```bash
jupyter notebook Heart_Disease_Prediction_Model.ipynb
```

---

## 📁 Project Structure

```
Heart_Disease_Prediction_Model/
│
├── Heart_Disease_Prediction_Model.ipynb    # Main Jupyter Notebook
├── heart_disease_dataset.csv               # Dataset (included in repo)
└── README.md                               # Project documentation
```

---

## 💡 Key Findings

- **Chest pain type (`cp`)** is one of the strongest predictors — asymptomatic chest pain (type 0) is paradoxically associated with higher heart disease risk in clinical studies.
- **Maximum heart rate (`thalach`)** shows a negative correlation with heart disease — lower peak heart rate is a significant risk indicator.
- **ST depression (`oldpeak`)** and **number of major vessels (`ca`)** are highly informative diagnostic features.
- **Exercise-induced angina (`exang`)** is a reliable binary risk indicator.
- **Age** and **sex** both contribute — male patients and older individuals show higher prevalence in the dataset.
- **Recall is prioritized** over precision — a false negative (predicting no disease when disease is present) is far more dangerous than a false positive in a clinical setting.

---

## 🔮 Future Improvements

- [ ] Deploy as a clinical decision-support web app using **Streamlit** or **Flask**
- [ ] Experiment with **Ensemble Methods** (Random Forest, XGBoost, Gradient Boosting) for improved accuracy
- [ ] Implement **cross-validation** and **GridSearchCV** for robust hyperparameter tuning
- [ ] Add **SHAP values** for model explainability — critical for clinical trust and transparency
- [ ] Incorporate **ROC curve comparison** across multiple models
- [ ] Expand with larger, multi-center clinical datasets for better generalization

---

## ⚠️ Disclaimer

> This project is built for **educational and research purposes only**. The predictions generated by this model are **not a substitute for professional medical advice, diagnosis, or treatment**. Always consult a qualified healthcare provider for any medical concerns.

---

## 👤 Author

**Ali Raza**
- GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it.

---

> ⭐ If you found this project helpful, please give it a star on GitHub!
