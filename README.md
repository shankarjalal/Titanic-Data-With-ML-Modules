## Titanic-Data-With-ML-Modules

This data performs a classification task using several machine learning models on the Titanic dataset.

Data Loading and Preprocessing:

The Titanic dataset is loaded using seaborn.
Irrelevant columns (deck, embark_town, alive, class, who, adult_male) are dropped.
Missing values in the 'age' column are filled with the mean age.
Rows with missing 'embarked' values are dropped.
Categorical features ('sex' and 'embarked') are label encoded.
All column data types are converted to integers.
Feature and Target Definition:

The 'survived' column is defined as the target variable (y).
All other columns are defined as features (X).
Data Splitting:

The data is split into training and testing sets using train_test_split.
Model Training and Evaluation:

Logistic Regression: A Logistic Regression model is trained and evaluated.
K-Nearest Neighbors (KNN): A KNN model is trained on scaled data and evaluated. Feature scaling is applied using StandardScaler.
Naive Bayes: A Gaussian Naive Bayes model is trained and evaluated.
Decision Tree: A Decision Tree model is trained on scaled data and evaluated. The decision tree is also visualized.
Support Vector Machines (SVM): An SVM model with an RBF kernel is trained on scaled data and evaluated.
Model Performance Comparison:

Accuracy scores, confusion matrices, and classification reports are calculated and printed for each model.
Based on the accuracy scores, the Support Vector Machine (SVM) model achieved the highest accuracy (0.8146).
