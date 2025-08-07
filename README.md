# Customer Churn Prediction

Predicting customer churn is essential for businesses, especially in competitive sectors like telecommunications. This project aims to analyze customer behavior and build machine learning models to predict whether a customer is likely to churn. These predictions help companies proactively retain customers and mitigate revenue loss.

---

## 🎯 Project Objective

- Build predictive models to classify customer churn.
- Identify key features influencing churn.
- Provide business insights through visualizations and model interpretation.

---

## 📁 Dataset

This project uses the **Telco Customer Churn** dataset from Kaggle:
🔗 [Telco Customer Churn by blastchar](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

- Dataset size: ~1 MB (suitable for GitHub)
- Contains data of ~7,000 customers
- Features include:
  - Demographic & subscription details (gender, tenure, contract type)
  - Service information (Internet, Phone, MultipleLines, Streaming)
  - Billing and payment methods
  - Churn indicator: `Yes` or `No`

---

## 🔍 Exploratory Data Analysis (EDA)

Performed data exploration to uncover patterns and dependencies:

- **Churn distribution** (imbalanced classes)
- Distribution of numeric features (`tenure`, `MonthlyCharges`, `TotalCharges`) by churn status
- Correlations among numerical variables and the `Churn`
- **Churn rate by categories**, such as `Contract`, `PaymentMethod`, `InternetService`

---

## 🧹 Data Preprocessing

Steps included:

1. Handle missing or blank entries (`TotalCharges` cleaned and converted to numeric)
2. Drop irrelevant columns (`customerID`)
3. Encode categorical features using **OneHotEncoding**
4. Standardize numeric features using **StandardScaler**
5. Split data into train/test sets (80/20 with stratification on churn)

---

## 🤖 Machine Learning Models

Two models were trained:

- **Logistic Regression**
- **Random Forest Classifier**

Both models are wrapped in pipelines that include preprocessing and model steps, ensuring reproducible workflows.

### Evaluation Metrics:
- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**
- **ROC-AUC** (optional)

---

## 📈 Performance Summary (Example Results)

| Model               | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|--------------------|----------|-----------|--------|----------|---------|
| Logistic Regression| 0.80     | 0.73      | 0.66   | 0.69     | ~0.82   |
| Random Forest       | 0.82     | 0.75      | 0.69   | 0.72     | ~0.85   |

Feature importances show that **tenure**, **MonthlyCharges**, and **Contract type** are key drivers influencing churn.

---

## 🗺️ Visualizations Included

- Count plot of churn vs. non-churn
- Histograms of numeric features segmented by churn category
- Correlation heatmap
- Bar plots showing churn rate by categorical variables
- Feature importance (from Random Forest)

---

## 🚀 How to Use This Repository

1. **Clone the repository**
   ```bash
   git clone https://github.com/vincchris/CustomerChurnPrediction.git
   cd CustomerChurnPrediction
