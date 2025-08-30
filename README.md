# DSA Lab 05: Regression Analysis

This lab contains two Jupyter notebooks demonstrating regression analysis using Python:

- `salary.ipynb`: Simple Linear Regression on Salary Data
- `Startups.ipynb`: Multiple Linear Regression on Startup Data

## Contents

- `salary_data.csv`: Dataset for salary prediction
- `Startups.csv`: Dataset for startup profit prediction
- `salary.ipynb`: Notebook for salary regression
- `Startups.ipynb`: Notebook for startup regression

---

## 1. Salary Prediction (`salary.ipynb`)

**Objective:** Predict salary based on years of experience using simple linear regression.

**Steps:**
1. Load the dataset (`salary_data.csv`) using pandas.
2. Visualize the relationship between years of experience and salary using matplotlib.
3. Fit a linear regression model using scikit-learn (`LinearRegression`).
4. Display model coefficients and intercept.
5. Predict salary for a given experience value.
6. Evaluate the model using statsmodels OLS summary.

**Libraries Used:** pandas, numpy, matplotlib, scikit-learn, statsmodels

---

## 2. Startup Profit Prediction (`Startups.ipynb`)

**Objective:** Predict startup profit based on R&D Spend, Administration, Marketing Spend, and State using multiple linear regression.

**Steps:**
1. Load the dataset (`Startups.csv`) using pandas.
2. Encode categorical variables (State) for regression.
3. Visualize relationships between each feature and profit using scatter plots.
4. Fit a multiple linear regression model using scikit-learn (`LinearRegression`).
5. Display model coefficients and intercept.
6. Evaluate the model using statsmodels OLS summary.

**Libraries Used:** pandas, numpy, matplotlib, scikit-learn, statsmodels

---

## How to Run

1. Open the notebooks (`salary.ipynb` and `Startups.ipynb`) in Jupyter or VS Code.
2. Run each cell sequentially to reproduce the analysis and results.
3. Ensure required Python packages are installed:
	- pandas
	- numpy
	- matplotlib
	- scikit-learn
	- statsmodels

## Author

- Name: Chanupa
- Course: IT3080
- Lab Sheet: 05 (2023)
