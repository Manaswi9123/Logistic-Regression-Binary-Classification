# Logistic-Regression-Binary-Classification
# 🎯 Binary Classification using Logistic Regression

This repository demonstrates the implementation of **Logistic Regression**, a powerful Supervised Learning algorithm used for classification tasks. Unlike Linear Regression which predicts continuous values, this project focuses on predicting distinct categories (Binary Classification).

---

## 🛠️ The Classification Stack
* **Python**: Core logic.
* **Pandas & NumPy**: For dataset manipulation and numerical analysis.
* **Matplotlib & Seaborn**: To visualize the Sigmoid curve and decision boundaries.
* **Scikit-Learn**: For the `LogisticRegression` model, data splitting, and performance metrics.

---

## 🧠 Key Concepts Implemented

### 1. The Sigmoid Function
Logistic Regression uses the **Sigmoid (Logit) Function** to map any real-valued number into a probability between 0 and 1:
$$P(y=1) = \frac{1}{1 + e^{-z}}$$
* If the probability is $\ge 0.5$, the model predicts **Class 1**.
* If the probability is $< 0.5$, the model predicts **Class 0**.

### 2. Model Training
* **Feature Selection:** Identifying the independent variables that influence the binary outcome.
* **Data Splitting:** Using `train_test_split` to ensure the classifier generalizes well to new data.
* **Fit & Predict:** Training the model to find the optimal decision boundary that separates the two classes.

### 3. Performance Evaluation
* **Model Score:** Using the `.score()` method to calculate the mean accuracy.
* **Predictions:** Testing the model with custom inputs to see which category it assigns.

---

## 📈 Why use Logistic Regression?
While "Regression" is in the name, it is a **Classification** tool. It is the industry standard for:
* **Medical Diagnosis:** (e.g., Has disease / Does not have disease).
* **Spam Detection:** (e.g., Is Spam / Is Not Spam).
* **Customer Churn:** (e.g., Will leave / Will stay).



---

## 🚀 How to Run

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)
