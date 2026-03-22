# 📌 Customer Purchase Prediction using Machine Learning

## 📊 Problem Statement

The objective of this project is to predict whether a customer will purchase a travel package based on their demographic and behavioral features.

This is a **Binary Classification Problem**:

* **1** → Customer will purchase
* **0** → Customer will not purchase

---

## 📁 Dataset

The dataset contains customer-related information such as:

* Age
* Income
* Marital Status
* Number of visits
* Travel preferences

These features are used to predict the target variable **`ProdTaken`**.

---

## ⚙️ Project Workflow

### 1. Data Loading & Exploration

* Loaded dataset using pandas
* Checked data types, structure, and missing values

### 2. Data Cleaning

* Fixed inconsistent categorical values (e.g., "Fe Male" → "Female")
* Removed extra spaces and standardized categories

### 3. Handling Missing Values

* Numerical features → filled using **median** (robust to outliers)
* Categorical features → filled using **mode** (most frequent value)

### 4. Feature Engineering

* Created new feature: **TotalVisiting**
* Removed redundant columns
* Dropped irrelevant feature: **CustomerID**

### 5. Train-Test Split

* Split data into training and testing sets
* Used **stratified sampling** to maintain class balance
* Avoided **data leakage** by splitting before preprocessing

### 6. Preprocessing (ColumnTransformer)

* Numerical features → **StandardScaler** (normalization)
* Categorical features → **OneHotEncoder** (convert text to numerical form)

### 7. Model Training

Trained multiple machine learning models:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

### 8. Hyperparameter Tuning

* Used **RandomizedSearchCV** to optimize model performance

### 9. Model Evaluation

Models were evaluated using:

* Accuracy
* F1 Score
* ROC-AUC Score

---

## 📈 Results

👉 **Best Model:** Random Forest
👉 **Evaluation Metric:** ROC-AUC

### ✔️ Why Random Forest performed best:

* Reduces overfitting by averaging multiple decision trees
* Handles noisy and structured data effectively
* Requires less intensive tuning compared to boosting models

*(You can optionally add exact scores here after running the notebook)*

---

## 🧠 Key Learnings

* Importance of proper **data preprocessing**
* Avoiding **data leakage** using pipelines
* Handling mixed data types with **ColumnTransformer**
* Comparing multiple models to select the best one
* Hyperparameter tuning improves performance

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd travel-ml-project
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

* Open `notebooks/customer_purchase_prediction.ipynb`
* Run all cells

---

## 📌 Project Structure

```
travel-ml-project/
│
├── data/
│   └── Travel.csv
│
├── notebooks/
│   └── customer_purchase_prediction.ipynb
│
├── README.md
├── requirements.txt
```

---

## 🔥 Future Improvements

* Handle imbalanced data (SMOTE)
* Add feature importance analysis
* Deploy model using Flask or Streamlit
* Add cross-validation for more robust evaluation

---

## 👨‍💻 Author

Arpit Patel

