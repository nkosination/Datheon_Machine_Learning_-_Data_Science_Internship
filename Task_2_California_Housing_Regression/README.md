\# California Housing Price Prediction



\## Project Overview



This project develops and evaluates machine learning regression models to predict median house values using the California Housing dataset.



The objective is to build an end-to-end regression workflow involving exploratory data analysis, data preprocessing, feature engineering, multicollinearity investigation, model training, hyperparameter tuning and evaluation.



\## Dataset



\- \*\*Source:\*\* California Housing dataset

\- \*\*Observations:\*\* 20,640

\- \*\*Original features:\*\* 9 numerical and 1 categorical

\- \*\*Target variable:\*\* `median\_house\_value`

\- \*\*Missing values:\*\* 207 in `total\_bedrooms`



The dataset contains historical housing information from California.



\## Project Structure



```text

Task\_2\_California\_Housing\_Regression/

├── data/

│   └── raw/

│       └── housing.csv

├── notebooks/

│   └── california\_housing\_regression.ipynb

├── reports/

├── src/

├── .gitignore

├── README.md

└── requirements.txt

```



\## Methodology



\### 1. Exploratory Data Analysis

\- Dataset inspection and descriptive statistics.

\- Missing-value and duplicate checks.

\- Distribution analysis and visualisation.

\- Correlation analysis.



\### 2. Feature Engineering



Created additional features:

\- `rooms\_per\_household`

\- `bedrooms\_per\_room`

\- `population\_per\_household`



\### 3. Data Preprocessing

\- Median imputation for missing numerical values.

\- Standardisation of numerical features.

\- One-hot encoding of categorical features.

\- Stratified train-test splitting using income categories.



\### 4. Regression Models



Three algorithms were trained and evaluated:



\- Ordinary Least Squares (OLS)

\- Ridge Regression (L2 regularisation)

\- Lasso Regression (L1 regularisation)



Ridge and Lasso hyperparameters were tuned using five-fold cross-validation.



\## Model Performance



| Model | RMSE | MAE | R² |

|---|---:|---:|---:|

| OLS | 66,803.14 | 48,966.31 | 0.6576 |

| Lasso | 66,875.15 | 48,987.30 | 0.6569 |

| Ridge | 66,906.29 | 48,997.38 | 0.6565 |



OLS achieved the best test-set performance among the three models.



\## Visualisations



The notebook includes:

\- Feature distribution plots.

\- Correlation heatmap.

\- Actual versus predicted plots.

\- Residual distribution plots.

\- Residuals versus predicted values.



\## Limitations



\- The target variable contains a cap at $500,001.

\- The dataset represents historical California housing conditions.

\- Model performance may be affected by multicollinearity and non-linear relationships.

\- The model should not be treated as a current property valuation tool.



\## Technologies Used



\- Python 3.12

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## How to Run



1\. Clone the repository.

2\. Navigate to the Task 2 project directory.

3\. Create and activate a Python virtual environment.

4\. Install dependencies:



```bash

pip install -r requirements.txt

```



5\. Open `notebooks/california\_housing\_regression.ipynb` in VS Code.

6\. Run all notebook cells.



\## Conclusion



This project demonstrates an end-to-end regression modelling workflow and compares the predictive performance of linear regression with two regularised alternatives.

