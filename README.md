Salary Prediction (Regression)

 Overview
This project predicts salary from common HR-style features:
- Age
- Gender
- Education Level
- Job Title
- Years of Experience

It demonstrates ML workflow using scikit-learn:
- preprocessing with ColumnTransformer
- one-hot encoding for categorical features
- scaling for numerical features
- training multiple regression models
- evaluating performance with standard regression metrics

 Dataset
The script expects a CSV named 'salary_data.csv' in the project folder with these exact columns:

- Age
- Gender
- Education Level
- Job Title
- Years of Experience
- Salary

If 'salary_data.csv' is not found, the script generates a synthetic demo dataset and saves it as 'salary_data.csv'.

 Models
- Linear Regression
- Ridge Regression
- Random Forest Regressor

 Metrics
- R²: how much of the salary variance the model explains (higher is better)
- MAE: average absolute error (lower is better)
- RMSE: like MAE, but penalizes large errors more (lower is better)

 Results (example run with n = 1000 samples)
From our run with 1,000 generated samples, we got approximately:

Linear Regression
- R²: ~0.86
- MAE: ~147,000
- RMSE: ~183,000

Ridge Regression
- R²: ~0.86
- MAE: ~147,000
- RMSE: ~183,000

Random Forest
- R²: ~0.75
- MAE: ~195,000
- RMSE: ~247,000


An R² around 0.8+ is strong for salary prediction because salary depends on many unobserved factors (bonuses, negotiation, company size, performance, etc.).  
With MAE ~147k, the model is typically off by about 5–6% of a ~2.5–3.0M salary range, which is a reasonable error level for this kind of problem.

Linear and Ridge performed best, suggesting the relationship between features and salary is largely linear.
