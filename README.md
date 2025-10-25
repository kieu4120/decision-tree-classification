# Project: Decision Tree Model for Credit Card Customer Churn (Google Colab Version)

### 1. Introduction

This project reproduces and analyzes a Decision Tree model to predict credit card customer churn. The primary goal is to build a high-performing model and rigorously evaluate its effectiveness using statistical methods, including k-fold cross-validation and hypothesis testing.

This version is intended for execution on Google Colaboratory.

### 2. Dataset

The dataset used is the "Credit Card Customers" dataset from Kaggle, which contains information on over 10,000 customers.

- Source: https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers

- Required dataset File (1.5 Mb): BankChurners.csv

### 3. How to Run This Project on Google Colab

- Open Google Colab: Go to colab.research.google.com.

- Upload the Notebook: Go to `File > Upload notebook...` and select the `.ipynb` file.

- Run the Setup Cell `(Block 1)`: Execute the first code cell to import necessary libraries. Colab typically has these pre-installed.

- Run the Data Loading Cell `(Block 2)`:

- Execute the second code cell.

- It will prompt you to `"Choose Files"`. Click the button and select the BankChurners.csv file from your computer to upload it to the Colab environment.

- Wait for the upload to complete `(it will show "100% done")`.

- Run Remaining Cells: Execute the rest of the notebook cells sequentially `(Blocks 3 through 7)` to preprocess the data, train the model, evaluate performance, and perform hypothesis testing.

### 4. Summary of Results

The Decision Tree model achieved 92.9% accuracy on the hold-out test set. 10-fold cross-validation yielded a mean accuracy of 90.9%, confirmed to be statistically significant (p < 0.001) compared to an 84% baseline via a one-sample t-test.
