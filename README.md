# Student Academic Performance Prediction

## Objective
Predict student academic performance as **Low, Middle, or High** using a dataset with many input columns.

## Dataset
xAPI-Edu-Data from Kaggle. It contains multiple academic, demographic, attendance, participation and parent-related features.

Target column: `Class`
- L = Low
- M = Middle
- H = High

## Model
Support Vector Machine (SVM) classification.

## Beginner-level workflow
1. Import libraries
2. Read CSV
3. Check shape, columns, data types and missing values
4. Visualize the dataset
5. Separate X and Y
6. Convert categorical values using `pd.get_dummies()`
7. Encode target using LabelEncoder
8. Standardize data
9. Train-test split
10. Train SVM
11. Predict
12. Accuracy, precision, recall and F1-score
13. Confusion matrix
14. Cross-validation
15. Save model

The coding style intentionally follows the beginner practical style in the supplied ML practical document: direct DataFrame operations, simple sklearn model creation, `fit()`, `predict()` and direct metric calls.
