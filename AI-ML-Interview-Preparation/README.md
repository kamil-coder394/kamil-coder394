# AI/ML Interview Preparation

A beginner-friendly, continuously updated collection of AI, Machine Learning, Python, and project-based interview questions with simple answers.

**Author:** Mohammad Kamil  
**GitHub:** https://github.com/kamil-coder394

## Contents

- [Day 01 — Machine Learning and Linear Regression](#day-01--machine-learning-and-linear-regression)
- [Student Performance Prediction Project](#student-performance-prediction-project)
- [How to use these notes](#how-to-use-these-notes)

## Day 01 — Machine Learning and Linear Regression

### 1. What is Machine Learning?

Machine Learning (ML) is a branch of Artificial Intelligence in which computers learn patterns from data and use those patterns to make predictions or decisions without being explicitly programmed for every task.

**Example:** An ML model can learn from previous house prices and estimate the price of a new house.

### 2. What is Linear Regression?

Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value. It finds a relationship between input features and the target using a best-fit straight line.

**Equation:** y = mx + c

- x: input feature
- y: predicted output
- m: slope
- c: intercept

**Example:** Predicting student marks from study hours.

### 3. What is supervised learning?

Supervised learning is a type of machine learning in which a model is trained using labelled data. Each training example contains input data and its correct output.

**Example:** Study hours and the corresponding student marks.

### 4. What is a feature?

A feature is an input variable used by a machine learning model to make a prediction.

**In our project:** Study_Hours is the feature.

### 5. What is a target variable?

A target variable is the output that a machine learning model is trained to predict.

**In our project:** Marks is the target variable.

### 6. What is the difference between training data and testing data?

- **Training data:** Used by the model to learn patterns.
- **Testing data:** Used to evaluate how well the trained model performs on unseen examples.

### 7. Why do we split a dataset into training and testing sets?

We split data to evaluate whether a model can generalize to unseen data instead of only performing well on the examples it has already learned.

### 8. What is overfitting?

Overfitting happens when a model learns the training data too closely, including noise or random details. It performs well on training data but poorly on new, unseen data.

### 9. What is underfitting?

Underfitting happens when a model is too simple to learn the important patterns in the data. It performs poorly on both training and testing data.

### 10. What is Scikit-learn?

Scikit-learn is a Python machine learning library that provides tools for data preprocessing, model training, prediction, and evaluation.

### 11. What does model.fit() do?

The fit() method trains a machine learning model using the supplied training data.

### 12. What does model.predict() do?

The predict() method uses a trained model to generate predictions for new input data.

### 13. What is Mean Absolute Error (MAE)?

MAE is the average of the absolute differences between actual and predicted values. A lower MAE generally indicates smaller prediction errors.

**Formula:**

MAE = (sum of |actual value - predicted value|) / number of observations

### 14. What is the R-squared (R²) score?

R² measures how much of the variation in the target variable is explained by the model. A value closer to 1 generally indicates a better fit. It should be interpreted along with other evaluation metrics and the dataset.

### 15. What is the purpose of random_state in train_test_split()?

random_state makes the random split reproducible. Using the same value allows us to get the same split again, assuming the data and settings remain unchanged.

## Student Performance Prediction Project

**Goal:** Predict student marks based on study hours using Linear Regression.

**Feature:** Study_Hours  
**Target:** Marks  
**Libraries:** pandas, matplotlib, scikit-learn, numpy

### Project workflow

1. Create or load the dataset.
2. Separate features (X) and target (y).
3. Split data into training and testing sets.
4. Create a Linear Regression model.
5. Train the model using fit().
6. Predict values using predict().
7. Evaluate predictions using MAE and R².
8. Visualize actual data and the regression line.

### Explain this project in an interview

"I built a beginner-level Student Performance Prediction project using Python and Linear Regression. The model uses study hours as an input feature to estimate student marks. I used pandas to prepare the dataset, Scikit-learn to split the data, train the model and evaluate predictions, and Matplotlib to visualize the relationship. I evaluated the model using Mean Absolute Error and the R-squared score."

**Important:** This is a small practice dataset created for learning. It is not a validated real-world student assessment model.

## How to use these notes

- Read a few questions every day.
- Try answering each question aloud without looking at the answer.
- Add your own examples and project experiences.
- Revise concepts and practice explaining your code.
- Add new topic-wise files as you learn more.

## Planned topics

- Python fundamentals and OOP
- NumPy and pandas
- Data preprocessing
- Regression and classification
- Model evaluation
- Decision Trees, Random Forest and KNN
- Neural Networks and Deep Learning
- NLP and Generative AI
- SQL and Git
- Project-based interview questions

---
*Learning in public — updating these notes as I build my AI/ML skills.*
