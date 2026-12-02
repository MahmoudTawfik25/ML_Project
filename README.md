# ML_Project
Telecom Customer Churn Analysis

Machine Learning project using the Telco Customer Churn dataset to analyze customer behavior through Classification, Regression, and Clustering.

Project Overview

Task| Model| Goal
Classification| Logistic Regression| Predict customer churn
Regression| Linear Regression| Predict monthly charges
Clustering| K-Means| Identify customer segments

Dataset

- 7,043 customers
- 21 features
- Target: "Churn"
- After cleaning: 7,032 customers

Data Cleaning

The project handles:

- Missing "TotalCharges" values
- Inconsistent service labels
- Duplicate records
- Outlier detection using the IQR method
- Categorical encoding
- Feature scaling

The 11 rows with blank "TotalCharges" were removed because they had "tenure = 0". No numerical outliers were detected after cleaning.

Classification

Logistic Regression with:

- 80/20 train-test split
- 5-fold cross-validation
- "class_weight="balanced""
- Grid Search for "C" and penalty

Best configuration:

C = 1
Penalty = L2
Solver = liblinear

Results

Metric| Score
Accuracy| 0.732
Precision| 0.498
Recall| 0.813
F1-Score| 0.617
ROC-AUC| 0.837
PR-AUC| 0.633

The model successfully identifies 81.3% of churners.

Regression

Linear Regression was used to predict "MonthlyCharges".

Results

Metric| Score
MAE| $0.748
RMSE| $0.988
R²| 0.9989

The very high R² is mainly explained by the additive pricing structure of the telecom services.

Clustering

K-Means was applied to identify customer segments.

- Tested "k = 2–8"
- Selected k = 4
- Silhouette Score: 0.154

The clusters are weakly separated, so they are interpreted as broad customer tendencies rather than distinct groups.

Key Findings

- Churn is highest among month-to-month customers.
- Churn decreases strongly as customer tenure increases.
- Fiber-optic customers have higher churn.
- Electronic-check customers are a high-risk group.
- Longer contracts are associated with lower churn.
- The classification model prioritizes recall to detect more potential churners.
- Customer segments show churn rates ranging approximately from 10% to 49%.

Project Structure

Telecom-Customer-Churn/
│
├── data/
├── Notebooks/
│   └── Telco_CustomerChurn.ipynb
├── Results/
├── Readme.md
└── Report.pdf

Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

References

- Kaggle, Telco Customer Churn Dataset
