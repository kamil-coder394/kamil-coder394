# Day 02 — Classification vs Regression

## 1. What is supervised learning?
Supervised learning is a machine-learning approach in which a model learns from labelled examples. Each training example contains input features and a known target.

## 2. What is regression?
Regression predicts a continuous numerical value, such as marks, house prices, temperature, or salary.

**Example:** Predicting a student's marks from study hours.

## 3. What is classification?
Classification predicts a category or class label, such as spam/not spam, pass/fail, or the species of a flower.

**Example:** Predicting whether an email is spam or not spam.

## 4. Classification vs Regression

| Point | Classification | Regression |
|---|---|---|
| Output | Class/category | Continuous number |
| Example | Spam or not spam | House price |
| Common algorithms | Logistic Regression, Decision Tree, KNN, SVM | Linear Regression, Decision Tree Regressor, Random Forest Regressor |
| Common metrics | Accuracy, Precision, Recall, F1-score | MAE, MSE, RMSE, R-squared |

## 5. What is the Iris dataset?
The Iris dataset is a classic labelled dataset containing measurements of iris flowers. Its four input features are sepal length, sepal width, petal length, and petal width. The target is the flower species: setosa, versicolor, or virginica.

## 6. What is a feature?
A feature is an input variable used by a model to make a prediction. In Iris, petal length is one feature.

## 7. What is a target or label?
The target is the value or category that the model learns to predict. In Iris, the target is the flower species.

## 8. Why is Iris classification a classification problem?
Because the model predicts one of three discrete flower species, not a continuous numerical value.

## 9. What is train-test split?
It separates labelled data into a training portion used to fit the model and a test portion used to evaluate it on data not used during training.

## 10. What is accuracy?
Accuracy is the proportion of test predictions that are correct:
`accuracy = correct predictions / total predictions`.

## 11. What is a confusion matrix?
A confusion matrix compares actual classes with predicted classes and shows correct and incorrect predictions for each class.

## 12. What is overfitting?
Overfitting occurs when a model learns the training data too closely, including noise, and performs poorly on new data.

## 13. What is K-Nearest Neighbors (KNN)?
KNN is a supervised algorithm that predicts a sample's class using the labels of its nearest training examples. The value of K controls how many neighbours are considered.

## 14. Why scale features for KNN?
KNN uses distances. Features with larger numeric scales can dominate those distances, so scaling helps features contribute more fairly.

## 15. What does model.fit() do?
It trains the model using the supplied training features and labels.

## 16. What does model.predict() do?
It uses the trained model to predict labels or values for new input samples.

## Quick revision
- Regression → predicts a number.
- Classification → predicts a class.
- Iris → 4 features, 3 species.
- KNN → class based on nearby labelled examples.
- Accuracy → fraction of correct predictions.
- Confusion matrix → summary of actual vs predicted classes.

## Practice
1. Is predicting tomorrow's temperature classification or regression? Why?
2. Is predicting whether a transaction is fraudulent classification or regression? Why?
3. Name the four Iris input features.
4. Why should the test set not be used to train the model?
