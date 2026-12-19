# Titanic_Survival_Prediction.ipynb
Titanic survival prediction using Decision Tree Classifier and Scikit-Learn
# Titanic Survival Prediction Using Decision Tree

## Project Overview
This project uses a Decision Tree Classifier to predict whether Titanic passengers survived or not.

## Objectives
- Prepare and clean the Titanic dataset.
- Split data into training and testing sets.
- Train a Decision Tree Classifier using Scikit-Learn.
- Compare model accuracy with a simple baseline.
- Evaluate performance using accuracy, confusion matrix and Mean Squared Error.
- Understand overfitting by testing different tree depths.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Dataset
Titanic dataset loaded using Seaborn.

Selected features:
- Passenger class
- Sex
- Age
- Fare

Target:
- Survival (0 = Did not survive, 1 = Survived)

## Model
DecisionTreeClassifier with max_depth=4 and random_state=42.

## Evaluation
The model was evaluated using:
- Accuracy
- Confusion Matrix
- Mean Squared Error
- Baseline Accuracy

Different tree depths were also tested to understand overfitting.

## Limitations
- Missing-value removal reduces the dataset size.
- Only four passenger features were used.
- Results depend on the train-test split.
- The model does not establish the causes of survival.

## Project File
Titanic_Survival_Prediction.ipynb

## Author
M.Rama Charitha
