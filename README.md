
# 🧠 Smart Outcome Predictor

> **An Ensemble Learning-Based Machine Learning System for Predicting Student Course Completion and Performance**

Predicting whether a student will successfully complete an online course and estimating their final performance score using multiple ensemble learning techniques including **Bagging, Boosting, Voting, and Stacking**.

---

## 🌐 Live Demo

**Web Application**

🔗 [Smart Outcome Predictor WebApp](https://smart-outcome-predictor-webapp.streamlit.app/)

> Experience real-time student outcome prediction through an interactive web interface.



---


# 🌐 Project Overview

Traditional machine learning models often produce unstable predictions due to high variance or limited learning capability. This project demonstrates how ensemble learning methods combine multiple weak and strong learners to produce more robust, accurate, and generalized predictions.

The project solves two real-world educational analytics problems:

* **Classification:** Predict whether a student will complete an online course.
* **Regression:** Predict the student's final performance score.


---

# 🎯 Project Objectives

* Implement Bagging Classifier & Regressor  
* Build an ensemble-based prediction system.  
* Implement AdaBoost, Gradient Boosting, LightGBM & XGBoost  
* Compare Hard Voting & Soft Voting  
* Build Stacking Classifier & Regressor  
* Evaluate Classification & Regression models  
* Recommend the best ensemble model



---

# 📂 Repository Structure

```text
Smart_Outcome_Predictor/
│
├── data/
│   └── Smart_Outcome_Predictor_Dataset.csv
│
├── notebooks/
│   ├── Smart_Outcome_Predictor.ipynb
│   ├── xgb_classifier.pkl
│   ├── xgb_regressor.pkl
│   ├── scaler.pkl
│   └── imputer.pkl
│
├── plot/
│   ├── task8_eda_targets.png
│   ├── task11_bagging_vs_single.png
│   ├── task14_adaboost_staged.png
│   ├── task17_gb_lr_heatmap.png
│   ├── task20_boosting_efficiency.png
│   ├── task23_boosting_comparison.png
│   ├── task25_hard_vs_soft.png
│   ├── task28_cv_classification.png
│   ├── task28_roc_confusion.png
│   ├── task29_regression_eval.png
│   ├── task30_feature_importance.png
│   └── task32_final_leaderboard.png
│
├── reports/
│   └── theory_report.pdf
│
└── README.md
```

---


# 📊 Dataset Information


[Smart_Outcome_Predictor_Dataset](./Smart_Outcome_Predictor_Dataset.csv)

The dataset contains student demographic, engagement and assessment information.

### Features

* age
* gender
* education_level
* study_hours_per_week
* attendance_rate
* assignments_completed
* quiz_attempts
* avg_quiz_score
* discussion_participation
* forum_posts
* time_spent_hours
* previous_course_score

### Target Variables

**Classification**

* `completion_status`

**Regression**

* `final_score`


---



# 📈 Key Visualizations

## 1️⃣ Bagging vs Single Model

![Bagging](plot/task11_bagging_vs_single.png)

**Insight:** Bagging improved stability compared to a single Decision Tree.

---

## 2️⃣ Gradient Boosting Analysis

![Gradient Boosting](plot/task17_gb_lr_heatmap.png)

**Insight:** Learning rate and estimators strongly influence model performance.

---

## 3️⃣ Boosting Model Comparison

![Boosting Comparison](plot/task23_boosting_comparison.png)

**Insight:** Modern boosting methods consistently outperform conventional ensembles.

---

## 4️⃣ Final Ensemble Summary

![Final Summary](plot/task32_final_leaderboard.png)

**Insight:** Ensemble methods achieved stronger generalisation across both prediction tasks.


---

# 🏆 Model Performance Summary

| Ensemble Method | Classification | Regression | Overall Performance |
|-----------------|---------------|------------|---------------------|
| Bagging | Good | Good | Good |
| AdaBoost | Very Good | Good | Very Good |
| Gradient Boosting | Excellent | Excellent | Excellent |
| LightGBM | Excellent | Excellent | Excellent |
| XGBoost | Excellent | Excellent | ⭐ Best |
| Voting | Excellent | — | Excellent |
| Stacking | Excellent | Excellent | ⭐ Best |

> **Note:** Exact evaluation scores are available in **Part F** of the Jupyter Notebook.


---

# 🥇 Best Performing Models

## Classification

### XGBoost Classifier

**Why It Was Selected**

- Highest Classification Accuracy
- Strong Precision and Recall
- Excellent Generalization
- Fast Training Performance
- Robust Against Overfitting

---

## Regression

### Stacking Regressor

**Why It Was Selected**

- Highest R² Score
- Lowest Prediction Error
- Strong Generalization Capability
- Combines Multiple Ensemble Learners
- Produces Stable Performance Across Different Data Samples


---

# 🔍 Key Findings

- Bagging reduces variance.
- Boosting learns from previous errors.
- LightGBM and XGBoost provide efficient training.
- Voting improves robustness.
- Stacking combines strengths of multiple learners.



---

# 💼 Business Recommendation

### Recommended Deployment Strategy

| Educational Goal | Recommended Model | Reason |
|------------------|-------------------|--------|
| Predict Course Completion | XGBoost Classifier | Highest classification performance with excellent robustness |
| Predict Final Student Score | Stacking Regressor | Highest predictive accuracy for regression |
| Fast Real-Time Prediction | LightGBM | Faster training and inference with competitive performance |
| Production Deployment | XGBoost + Stacking | Best overall balance of robustness, stability and predictive capability |

> These ensemble models can assist educational institutions in identifying at-risk students early, estimating academic performance, and enabling timely interventions for improved learning outcomes.


---

# 🛠️ Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- LightGBM
- XGBoost
- Jupyter Notebook

---

# 🚀 Quick Start

### Clone Repository

```bash
git clone https://github.com/PareeSojitra0803/Smart_Outcome_Predictor.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter xgboost lightgbm
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
Smart_Outcome_Predictor.ipynb
```

and run all cells sequentially.



---

# 🔗 Project Resources


* 🌐 Live Web App: [Smart Outcome Predictor WebApp](https://smart-outcome-predictor-webapp.streamlit.app/)
* 💻 Web App Source: [WebApp GitHub Repository](https://github.com/PareeSojitra0803/Smart_Outcome_Predictor_WebApp)
* 📓 Notebook: [Smart_Outcome_Predictor.ipynb](./notebooks/Smart_Outcome_Predictor.ipynb)
* 📊 Dataset: [Smart_Outcome_Predictor_Dataset.csv](./data/Smart_Outcome_Predictor_Dataset.csv)
* 📈 Visualizations: [Graphs](./plot/)
* 📄 Theory Report: [theory_report.pdf](./reports/theory_report.pdf)
* 📘 README: [README.md](./README.md)


---

# 👩‍💻 Author

### *Paree G. Sojitra*

> *Transforming educational data into actionable insights through Ensemble Machine Learning.* ⭐
