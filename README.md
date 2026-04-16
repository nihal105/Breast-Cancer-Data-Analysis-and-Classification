# Breast Cancer Data Analysis & Classification

## Overview

This project focuses on analyzing and building machine learning models to **predict whether a tumor is malignant or benign** using the Breast Cancer dataset.

The project combines **data analysis, visualization, and classification algorithms** to understand patterns and make accurate predictions.

---

##  Objective

The main goal of this project is to:

* Perform **Exploratory Data Analysis (EDA)** on breast cancer data
* Detect patterns and relationships between features
* Build and evaluate multiple **classification models**
* Achieve high accuracy in predicting tumor diagnosis

---

##  Dataset

* Source: **Scikit-learn Breast Cancer Dataset**
* Total Samples: **569**
* Features: **30 numerical features**
* Target Classes:

  * **0 → Malignant (Cancerous)**
  * **1 → Benign (Non-cancerous)**

---

##  Technologies Used

* Python 
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

##  Project Workflow

### 1. Data Loading

* Dataset loaded using `sklearn.datasets`

### 2. Data Preprocessing

* Converted dataset into Pandas DataFrame
* Checked for missing values
* Removed duplicates (if any)

### 3. Exploratory Data Analysis (EDA)

* Statistical summary of features
* Correlation heatmap
* Boxplots to detect outliers
* Distribution plots

### 4. Feature Engineering

* Feature scaling using `StandardScaler`
* Train-test split

### 5. Model Building

Implemented multiple classification algorithms:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)

### 6. Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report
* Model comparison

---

##  Results

* Models achieved **high accuracy** due to well-structured dataset
* **Random Forest / SVM** generally performed best
* Clear separation between malignant and benign cases

---

##  Visualizations Included

*  Correlation Heatmap
*  Boxplots (Outlier Detection)
*  Feature Distributions
*  Model Performance Comparison

---

##  Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Feature selection techniques
* Model deployment using Flask/Streamlit
* Add real-time prediction interface

---

##  Disclaimer

This project is for **educational purposes only** and should not be used for real medical diagnosis.

---

##  Contributing

Contributions are welcome!
Feel free to fork the repository and submit pull requests.

---

##  License

This project is licensed under the **MIT License**.

---

##  Author

**Nihal**

---
