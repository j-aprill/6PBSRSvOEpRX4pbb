# 📊 Predictive Classification with Logistic Regression and KNN (`Logistic_Final.ipynb`, 'KNN_Model.opynb')

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Scikit--Learn-Logistic%20Regression-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Complete-success.svg)]()

> This is a structured machine learning classification model built using **Logistic Regression** to model binary outcomes, emphasizing feature interpretation, and evaluation metrics. A **K Nearest Neighbor** Model was also built to compare, but the logistic regression was the model chosen as the final model as it was a better fit for the business's needs. 

---

## 🎯 Executive Summary
* **Project Overview:** This project utilizes a logistic regression model to predict happy customers for an e-commerce company. The model suggests that products arriving on-time and satisfaction with the currier have a positive impact on customer happiness. The price of the item did not have a significant impact on the model. 
* **Core Technical Competency:** End-to-end logistic regression and KNN classification pipelines implemented using Python, Pandas, Scikit-Learn. Matplotlib was used for data visualization.
* **Metrics & Interpretability:** Each of these models uses cross validation on this small dataset to address issues of data overfitting. Accuracy is the primary metric used for model evaluation, but Precision, Recall, and F1 scores are also reported. For the logistic regression feature importance is charted and examined as well as the logits.

---

## 🔄 Project Workflow & Step-by-Step Flow

Here is the structured data science workflow followed within `Logistic_Final.ipynb`:

### Step 1: Exploratory Data Analysis & Data Cleaning
* **Data Hygiene:** examined missing values and outliers, as well as the shape and structure of the data.
* **Distribution & Correlation:** Analyzed feature distributions and multi-collinearity (using Correlation Matrices / VIF) to ensure model stability.

### Step 2: Data Preprocessing & Feature Engineering
The data set was small, clean, and already encoded into numerical data.

### Step 3: Model Training & Optimization
* **Baseline Logistic Regression:** Trained an initial logistic regression model using Scikit-Learn.
* **Regularization Tuning:** Experimented with L1 (Lasso) and L2 (Ridge) regularization to prevent overfitting and perform feature selection.

### Step 4: Model Evaluation & Performance Metrics
* **Confusion Matrix:** Analyzed Type I and Type II errors.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python
* **Machine Learning & Stats:** Scikit-Learn
* **Data Processing & Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

---

## 💡 Key Technical Insights & Interpretability

* **Feature Coefficients:** Logictic Regression was chosen in part due to the size of the dataset, but it also allows for direct interpretation of feature importance via coefficients and odds ratios—identifying exactly which factors drive the target prediction.
* **Model Simplicity vs. Performance:** Demonstrates how a well-tuned linear classifier can achieve strong predictive performance while maintaining full transparency for stakeholders.

---


## 🏁 Concluding Remarks & Future Scope

### What This Project Demonstrates
This project showcases an ability to implement a rigorous statistical machine learning pipeline, tune regularization parameters, interpret feature coefficients accurately, and evaluate classification models using industry-standard metrics.

---
*Feel free to reach out if you'd like to discuss the modeling choices, feature engineering, or statistical findings in greater detail!*
