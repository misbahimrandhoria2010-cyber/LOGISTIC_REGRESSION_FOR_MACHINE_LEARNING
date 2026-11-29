Logistic Regression:

A simple machine learning project that uses Logistic Regression to predict whether a workflow robot's processed record needs manual review.
this is synthetic data only for learning

Features (X): Errors, Delay_min
Target (y): Review (0 = No, 1 = Yes)

The model learns from past records how errors and delays relate to review decisions, then outputs the probability that a new record should be flagged. Built with Python and scikit-learn.
Workflow
EDA: shape, dtypes, missing values, class balance, distributions

Encoding: categorical → numeric (target already binary)

Train/Test Split: 80/20,75/25 stratify=y (same class ratio in both sets), fixed random_state=42 (reproducible, never tuned to boost scores)

Model Training: LogisticRegression().fit(X_train, y_train)

Prediction: predict for classes, predict_proba for review probability

Visualization: confusion matrix, ROC curve, probability curve

Error Analysis: precision, recall, F1, ROC-AUC, then inspect misclassified records


tags: machine-learning logistic-regression classification scikit-learn python
