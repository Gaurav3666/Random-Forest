# Random-Forest
This project demonstrates the internal working of the Random Forest algorithm by manually creating an ensemble of Decision Tree Classifiers using random row sampling, random feature selection, and majority voting instead of using Scikit-learn's Random Forest Classifier.
# 🌲 Manual Random Forest Implementation

## 📌 Project Overview

This project demonstrates the working principle of the Random Forest algorithm by manually implementing its core workflow instead of using Scikit-learn's `RandomForestClassifier`.

Rather than relying on the built-in Random Forest model, multiple `DecisionTreeClassifier` models are trained on different randomly generated subsets of the dataset. The final prediction is obtained using **majority voting**, providing a practical understanding of ensemble learning.

> **Note:** This project is **not** a from-scratch implementation of Random Forest. It uses Scikit-learn's `DecisionTreeClassifier` as the base learner while manually implementing the ensemble logic.

---

## 🚀 Features

* Manual bootstrap (row) sampling
* Random feature (column) sampling
* Combined row and feature sampling
* Training multiple Decision Tree Classifiers
* Majority voting for final predictions
* Performance evaluation using classification metrics

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib (if used)
* Jupyter Notebook

---

## 📂 Project Workflow

1. Load and preprocess the dataset.
2. Generate random bootstrap samples (rows).
3. Select random subsets of features (columns).
4. Train multiple `DecisionTreeClassifier` models.
5. Collect predictions from all trees.
6. Apply majority voting to generate the final prediction.
7. Evaluate the model using appropriate classification metrics.

---

## 📊 Machine Learning Concepts Covered

* Ensemble Learning
* Decision Trees
* Bootstrap Sampling (Bagging)
* Random Feature Selection
* Majority Voting
* Classification

---

## 🎯 Purpose

The goal of this project is to gain a deeper understanding of how the Random Forest algorithm works internally by manually implementing its ensemble mechanism instead of directly using `RandomForestClassifier`.

---

## 📈 Future Improvements

* Build the Decision Tree algorithm completely from scratch.
* Add Out-of-Bag (OOB) error estimation.
* Support parallel tree training.
* Compare results with Scikit-learn's `RandomForestClassifier`.
* Perform hyperparameter tuning and cross-validation.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork the repository and submit a pull request.

---

## ⭐ If you found this project useful, consider giving it a star!
# 🌲 Manual Random Forest Implementation

## 📌 Project Overview

This project demonstrates the working principle of the Random Forest algorithm by manually implementing its core workflow instead of using Scikit-learn's `RandomForestClassifier`.

Rather than relying on the built-in Random Forest model, multiple `DecisionTreeClassifier` models are trained on different randomly generated subsets of the dataset. The final prediction is obtained using **majority voting**, providing a practical understanding of ensemble learning.

> **Note:** This project is **not** a from-scratch implementation of Random Forest. It uses Scikit-learn's `DecisionTreeClassifier` as the base learner while manually implementing the ensemble logic.

---

## 🚀 Features

* Manual bootstrap (row) sampling
* Random feature (column) sampling
* Combined row and feature sampling
* Training multiple Decision Tree Classifiers
* Majority voting for final predictions
* Performance evaluation using classification metrics

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Matplotlib (if used)
* Jupyter Notebook

---

## 📂 Project Workflow

1. Load and preprocess the dataset.
2. Generate random bootstrap samples (rows).
3. Select random subsets of features (columns).
4. Train multiple `DecisionTreeClassifier` models.
5. Collect predictions from all trees.
6. Apply majority voting to generate the final prediction.
7. Evaluate the model using appropriate classification metrics.

---

## 📊 Machine Learning Concepts Covered

* Ensemble Learning
* Decision Trees
* Bootstrap Sampling (Bagging)
* Random Feature Selection
* Majority Voting
* Classification

---

## 🎯 Purpose

The goal of this project is to gain a deeper understanding of how the Random Forest algorithm works internally by manually implementing its ensemble mechanism instead of directly using `RandomForestClassifier`.

---

## 📈 Future Improvements

* Build the Decision Tree algorithm completely from scratch.
* Add Out-of-Bag (OOB) error estimation.
* Support parallel tree training.
* Compare results with Scikit-learn's `RandomForestClassifier`.
* Perform hyperparameter tuning and cross-validation.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome. Feel free to fork the repository and submit a pull request.

---

## ⭐ If you found this project useful, consider giving it a star!
