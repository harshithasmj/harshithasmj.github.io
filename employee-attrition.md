---
title: Employee Attrition Prediction
layout: default
parent: Projects
nav_order: 4
permalink: /projects/employee_attrition.html
---

# Employee Attrition Prediction

Goal: Use machine learning to find patterns in employee data that predict whether an employee will leave or stay, to help HR understand what drives attrition.

Dataset IBM HR employee attrition data from Kaggle: https://www.kaggle.com/datasets/patelprashant/employee-attrition/data 1,470 employees, 35 columns. 237 employees left (about 16%), so the data is imbalanced.

Method

Explored the data (age and monthly income distributions, class balance)
Split the data 80/20 into training and test sets (random_state=42)
One-hot encoded the categorical columns
Trained decision tree classifiers: a depth-3 tree to visualize the main splits, and a full tree to measure performance
Evaluated with accuracy and a confusion matrix

Results

Test accuracy: 0.78
Confusion matrix: 220 true negatives, 35 false positives, 30 false negatives, 9 true positives
The model caught only 9 of the 39 employees who actually left, so accuracy alone is misleading on this imbalanced data
In the depth-3 tree, overtime was the first split, followed by total working years, monthly income, and business travel

Next steps 

Try logistic regression, handle the class imbalance (class weights or resampling), and adjust the decision threshold to reduce false negatives.

---

## Full notebook

<iframe src="https://nbviewer.org/github/harshithasmj/Employee-Attrition/blob/main/Employee_Attrition_1.ipynb" title="Employee Attrition notebook" loading="lazy" style="width:100%; height:85vh; min-height:600px; border:1px solid #ddd; border-radius:8px;"></iframe>.

[Open the notebook in a new tab](https://nbviewer.org/github/harshithasmj/Employee-Attrition/blob/main/Employee_Attrition_1.ipynb){:target="_blank"}
