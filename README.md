# 💼 Employee Salary Prediction Using Machine Learning

## 📌 Project Overview

The **Employee Salary Prediction** project is a Machine Learning-based predictive analysis system designed to estimate an employee's monthly salary based on various professional and demographic factors.

The project uses **Multiple Linear Regression**, a supervised machine learning algorithm, to understand the relationship between employee characteristics and salary levels.

By analyzing factors such as work experience, educational qualifications, professional certifications, performance ratings, and city tier, the model predicts an estimated monthly salary in Indian Rupees (INR).

The primary objective of this project is to demonstrate how data analytics and machine learning can support salary estimation, compensation analysis, and data-driven human resource management decisions.

---

## 🎯 Project Objectives

- Analyze the relationship between employee characteristics and salary.
- Identify important factors influencing employee compensation.
- Perform data cleaning and preprocessing to improve data quality.
- Develop a Multiple Linear Regression model for salary prediction.
- Evaluate model performance using standard regression evaluation metrics.
- Visualize salary trends, correlations, and prediction errors.
- Demonstrate the practical application of Machine Learning in Human Resource Analytics.

---

## 📊 Dataset Description

The dataset contains employee-related information used to train and evaluate the prediction model.

**Dataset Information:**
- Initial Records: 2,000 employees
- Total Features: 7 original columns
- Records After Duplicate Removal: 1,982
- Final Records Used for Modeling: 1,974
- Target Variable: Monthly Salary (INR)

### Dataset Features

| Feature | Description |
|---|---|
| emp_id | Unique employee identification |
| experience_years | Total professional experience in years |
| education_level | Employee's educational qualification |
| certifications | Number of professional certifications |
| performance_rating | Employee performance rating |
| city_tier | City classification based on tier |
| monthly_salary_inr | Employee's monthly salary in INR |

### Machine Learning Variables

**Independent Variables (X):**
1. Experience Years
2. Education Level
3. Certifications
4. Performance Rating
5. City Tier

**Dependent Variable (Y):**
- Monthly Salary (INR)

---

## 🛠️ Technologies & Libraries Used

The project was developed using Python and popular Data Science and Machine Learning libraries.

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning model development |
| Statsmodels | Statistical analysis and OLS regression |
| Jupyter Notebook | Development environment |

---

## ⚙️ Project Workflow

### 1. Data Loading and Exploration

- Imported the dataset using Pandas.
- Examined the first five records.
- Checked dataset structure, data types, and dimensions.
- Identified missing values and duplicate records.

### 2. Data Cleaning

Performed data cleaning to improve dataset quality.

- Identified and removed 18 duplicate records.
- Standardized categorical values in education and city-tier columns.
- Identified missing values in experience, certifications, and city tier.
- Removed invalid values from performance ratings and certification counts.

### 3. Handling Missing Values

Missing numerical values were replaced using the median of their respective columns.

The following features were processed:
- Experience Years
- Certifications
- Performance Rating

Missing city-tier values were handled using mode imputation after categorical encoding.

### 4. Feature Encoding

Categorical variables were converted into numerical values to make them suitable for machine learning.

**Education Level Encoding:**

| Education | Encoded Value |
|---|---|
| Graduate | 1 |
| Postgraduate | 2 |
| Doctorate | 3 |

**City Tier Encoding:**

| City Tier | Encoded Value |
|---|---|
| Tier 3 | 1 |
| Tier 2 | 2 |
| Tier 1 | 3 |

### 5. Exploratory Data Analysis (EDA)

Visual analysis was performed to understand the relationship between employee characteristics and salary.

Visualizations included:
- Experience vs. Monthly Salary Scatter Plot
- Regression Fit Visualization
- Correlation Matrix Heatmap
- Residual vs. Predicted Salary Plot
- Residual Distribution Histogram

### 6. Model Development

A Multiple Linear Regression model was developed using Scikit-learn.

The dataset was divided into:

- Training Dataset: 80%
- Testing Dataset: 20%

The random state was set to 42 to ensure reproducibility.

The model was trained using five independent variables to predict the monthly salary of employees.

### 7. Model Evaluation

The model was evaluated using three standard regression metrics:

- Mean Squared Error (MSE)
- R-squared (R²)
- Mean Absolute Error (MAE)

Additionally, an Ordinary Least Squares (OLS) regression analysis was performed using Statsmodels for detailed statistical diagnostics.

---

## 📈 Model Performance & Results

The trained Multiple Linear Regression model achieved the following results on the test dataset:

| Evaluation Metric | Obtained Result |
|---|---:|
| R-squared (R²) | 0.9281 |
| Mean Squared Error (MSE) | 42,591,583.36 |
| Mean Absolute Error (MAE) | ₹4,332.23 |

### Interpretation

**R-squared: 0.9281**

The model explains approximately 92.81% of the variation in monthly employee salaries within the test dataset.

**Mean Absolute Error: ₹4,332.23**

On average, the model's salary predictions differ from the actual salaries by approximately ₹4,332.23.

**Mean Squared Error: 42,591,583.36**

This metric measures the average squared difference between actual and predicted salary values.

Overall, the model demonstrates a strong relationship between the selected employee attributes and monthly salary in the given dataset.

---

## 🔍 Statistical Analysis Using OLS Regression

To further understand the influence of individual features, an Ordinary Least Squares (OLS) regression model was developed using Statsmodels.

### OLS Regression Results

| Statistical Measure | Result |
|---|---:|
| R-squared | 0.932 |
| Adjusted R-squared | 0.932 |
| F-statistic | 5399 |
| Observations | 1,974 |

The OLS analysis also showed statistically significant relationships between all five selected predictors and monthly salary (p-values below 0.001).

This provides additional statistical insight into the relationship between employee characteristics and compensation.

---

## 🧪 Sample Salary Prediction

The trained model was tested with a sample employee profile:

| Parameter | Input |
|---|---:|
| Experience | 10 Years |
| Education Level | Postgraduate |
| Certifications | 3 |
| Performance Rating | 4.0 |
| City Tier | Tier 3 |

**Predicted Monthly Salary: ₹78,551.59**

This demonstrates how the trained model can estimate an employee's monthly salary based on the provided input features.

---

## 📁 Project Structure

```text
Employee-Salary-Prediction/
│
├── Employee_Salary_Prediction.ipynb
│
├── chirasree_linear_regression.xlsx
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Employee-Salary-Prediction.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Employee-Salary-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels openpyxl jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `Employee_Salary_Prediction.ipynb` and execute the cells sequentially.

**Note:** Place the Excel dataset in the project directory and update the dataset path in the notebook to match its location.

---

## 💡 Business Applications

This project demonstrates how Machine Learning can contribute to Human Resource Management and business decision-making.

Potential applications include:

- Employee compensation analysis.
- Salary benchmarking and estimation.
- HR analytics and workforce planning.
- Understanding salary-related factors.
- Supporting data-driven compensation decisions.
- Identifying relationships between employee performance, qualifications, and salary.

---

## 🔮 Future Improvements

The project can be further enhanced through:

1. **Advanced Machine Learning Algorithms:** Experiment with Random Forest Regression, Decision Tree Regression, and Gradient Boosting.
2. **Model Optimization:** Apply hyperparameter tuning and cross-validation.
3. **Feature Engineering:** Explore additional factors such as job role, industry, company size, and years at the current organization.
4. **Improved Encoding:** Evaluate One-Hot Encoding and alternative categorical encoding methods.
5. **Interactive Dashboard:** Develop a Streamlit-based application for real-time salary predictions.
6. **Model Deployment:** Deploy the trained model through a web application or API.
7. **Model Diagnostics:** Conduct more comprehensive checks of regression assumptions and predictive performance.

---

## ⚠️ Limitations

- Predictions depend on the quality and representativeness of the available dataset.
- The model uses a linear relationship between predictors and salary.
- The dataset does not include additional factors such as job designation, industry, company size, or employment type.
- The predicted salary should be treated as an estimate rather than an actual compensation recommendation.
- The results may not generalize to employee populations outside the dataset.

---

## 👨‍💻 Author

**Saikat Prodhan**

MBA | Marketing Major | Business Analytics Minor

Interested in Data Analytics, Business Intelligence, Marketing Analytics, and Machine Learning.

---

## 📌 Conclusion

The Employee Salary Prediction project successfully demonstrates the application of Multiple Linear Regression in predicting employee salaries using relevant professional and demographic characteristics.

Through data preprocessing, exploratory data analysis, feature encoding, model training, and statistical evaluation, the project achieved an R-squared score of 92.81% on the test dataset.

This project highlights the importance of integrating Data Analytics and Machine Learning into business functions, particularly Human Resource Management, to support informed and data-driven decision-making.

---

⭐ **If you find this project useful, feel free to explore the repository and share your feedback!**
