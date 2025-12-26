# Loan-Status-Prediction.ipynb
.

🏦 Loan Status Prediction using Support Vector Machine (SVM)

This project focuses on predicting whether a loan application will be approved or rejected using Machine Learning (Support Vector Machine) based on applicant details such as income, education, credit history, and property area.

The complete workflow includes data preprocessing, visualization, feature engineering, model training, evaluation, and prediction.

📌 Project Overview

Banks receive thousands of loan applications daily. Manually verifying each application is time-consuming and error-prone.
This project automates loan approval prediction using historical data and machine learning.

Problem Type: Binary Classification
Target Variable: Loan_Status (0 = Rejected, 1 = Approved)

📂 Dataset Information

Source: Loan Prediction Dataset

Rows after cleaning: 480

Columns: 13

Target column: Loan_Status

Key Features:

Gender

Married

Dependents

Education

Self Employed

Applicant Income

Coapplicant Income

Loan Amount

Loan Amount Term

Credit History

Property Area

🔧 Technologies & Libraries Used

Python

NumPy

Pandas

Seaborn

Scikit-learn

Google Colab / Jupyter Notebook

⚙️ Project Workflow
1️⃣ Import Dependencies

Essential Python libraries for data handling, visualization, and modeling.

2️⃣ Data Collection & Exploration

Loaded dataset using Pandas

Checked shape, structure, and statistics

Identified missing values

3️⃣ Data Cleaning

Removed missing values using dropna()

Converted categorical features into numerical values

Replaced 3+ dependents with 4

Label encoded the target variable

4️⃣ Data Visualization

Education vs Loan Status

Marital Status vs Loan Status
Used Seaborn count plots for better insights.

5️⃣ Feature Engineering

Converted all categorical columns into numerical format

Separated features (X) and target (Y)

6️⃣ Train-Test Split

Training Data: 90%

Testing Data: 10%

Used stratified sampling to maintain class balance

🤖 Model Used
Support Vector Machine (SVM)

Kernel: Linear

Ideal for small-to-medium sized datasets

Works well for binary classification problems

📊 Model Performance
Dataset	Accuracy
Training Data	79.86%
Testing Data	83.33%

The model generalizes well with minimal overfitting.

🔮 Predictive System

The trained model can take new applicant details as input and predict whether the loan will be Approved (1) or Rejected (0).

This makes the system suitable for real-world loan approval automation.

🚀 Future Improvements

Handle missing values using imputation instead of dropping

Try other models (Logistic Regression, Random Forest, XGBoost)

Feature scaling for better SVM performance

Deploy using Streamlit / Flask

Hyperparameter tuning using GridSearchCV

📌 Conclusion

This project demonstrates a complete end-to-end Machine Learning pipeline for a real-world classification problem.
It showcases skills in data preprocessing, EDA, ML modeling, evaluation, and prediction, making it ideal for Data Science & ML portfolios.

👤 Author

Fajlur Rahman
Data Scientist | Machine Learning | GenAI Learner

📌 If you like this project, don’t forget to ⭐ star the repository!
