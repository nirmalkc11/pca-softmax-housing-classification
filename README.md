\# PCA + Softmax Housing Classification



\## Overview

This project applies dimensionality reduction and classification techniques to the California Housing dataset. The original regression problem is transformed into a multi-class classification task, and model performance is evaluated before and after applying PCA.



\## Dataset

\- California Housing dataset (sklearn)

\- Continuous target converted into 3 classes:

&#x20; - Low

&#x20; - Medium

&#x20; - High



\## Features

\- Exploratory Data Analysis (EDA) with visualizations

\- Feature scaling using StandardScaler

\- Softmax (Logistic Regression) classification

\- Dimensionality reduction using PCA

\- Model comparison across different PCA components

\- Stratified 5-fold cross-validation



\## Technologies Used

\- Python

\- NumPy

\- Pandas

\- Matplotlib / Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## Model Workflow

1\. Load and explore dataset

2\. Convert regression target into classification labels

3\. Perform feature scaling

4\. Train Logistic Regression (Softmax)

5\. Apply PCA with different component sizes

6\. Evaluate and compare model performance



\## Results

\- PCA helps analyze trade-off between dimensionality and accuracy

\- Cross-validation provides robust model evaluation



\## How to Run

```bash

jupyter notebook pca_softmax_housing_analysis.ipynb

## Author
Nirmal K C

