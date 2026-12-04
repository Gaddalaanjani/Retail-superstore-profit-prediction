# Retail-superstore-profit-prediction

# Superstore Profit Prediction | End-to-End Data Analytics & Machine Learning

## 📌 Project Overview

This project focuses on analyzing retail business data and developing a Machine Learning model to predict transaction-level profit using the Sample Superstore dataset.

The project involves data analysis, data cleaning, exploratory data analysis (EDA), feature engineering, and regression modeling to identify business patterns and estimate profitability.

The main objective is to transform raw retail data into meaningful business insights and apply Machine Learning techniques to predict profit.

## 🎯 Business Objectives

- Analyze overall sales and profitability.
- Identify high-performing and loss-making products.
- Understand customer segments and regional performance.
- Explore the relationship between discounts and profit.
- Build regression models to predict transaction-level profit.
- Compare multiple Machine Learning algorithms.

## 📂 Dataset Description

**Dataset:** Sample Superstore Dataset

The dataset contains retail transaction information, including:

- Order ID
- Order Date
- Ship Date
- Customer ID
- Customer Name
- Segment
- Region
- Category
- Sub-Category
- Product Name
- Sales
- Quantity
- Discount
- Profit

**Dataset Size:** 9,994 rows and 21 original columns.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and ML |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| VS Code | Development environment |

## 🔍 Project Workflow

### 1. Data Analysis and Exploratory Data Analysis (EDA)

- Loaded and inspected the dataset.
- Analyzed data structure and statistical summaries.
- Explored sales and profit distribution.
- Analyzed regional and category-wise performance.
- Studied monthly sales trends.
- Investigated discount and profitability relationships.
- Created visualizations to identify business patterns.

### 2. Data Cleaning and Feature Engineering

- Checked missing values and duplicate records.
- Converted date columns into datetime format.
- Created new features such as:
  - Order Year
  - Order Month
  - Month Name
  - Order Day
  - Days to Ship
  - Profit Margin
- Validated the cleaned dataset.
- Prepared data for Machine Learning.

### 3. Machine Learning – Profit Prediction

**Problem Type:** Supervised Learning – Regression

**Target Variable:** Profit

**Input Features:**
- Sales
- Quantity
- Discount
- Category
- Sub-Category
- Segment
- Region
- Ship Mode
- Days to Ship

### 4. Regression Models Implemented

Five regression algorithms were trained and compared:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Polynomial Regression
5. Random Forest Regression

### 5. Model Evaluation

The models were evaluated using:

- MAE – Mean Absolute Error
- MSE – Mean Squared Error
- RMSE – Root Mean Squared Error
- R² Score – Coefficient of Determination

Model performance was compared to identify the best-performing regression model.

### 6. Cost Function and Gradient Descent

- Implemented Mean Squared Error cost function manually.
- Implemented Gradient Descent using Python and NumPy.
- Observed cost reduction across iterations.
- Understood how model parameters are optimized.

## 📊 Key Business Insights

- Identified category-wise sales and profitability patterns.
- Analyzed regional sales performance.
- Investigated loss-making products and transactions.
- Explored the impact of discounts on profitability.
- Developed a regression-based approach to estimate transaction profit.

## 📈 Project Outcome

This project provided practical experience in:

- Data preprocessing and exploratory analysis.
- Feature engineering.
- Regression algorithms.
- Cost function and gradient descent.
- Model evaluation and comparison.
- Predicting profit using Machine Learning.

## 📁 Project Structure

```text
Superstore-Profit-Prediction/
│
├── Dataset/
│   └── Sample - Superstore.csv
│
├── Notebooks/
│   ├── Data_Analysis.ipynb
│   ├── Data_Cleaning.ipynb
│   └── Profit_Prediction.ipynb
│
├── Models/
│   └── best_model.pkl
│
├── README.md
└── requirements.txt
```

*Update the folder and file names to match your actual VS Code project.*

## ⚙️ How to Run the Project

### Step 1: Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the project directory

```bash
cd Superstore-Profit-Prediction
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the notebooks

Open the project in VS Code or Jupyter Notebook and execute the notebooks in the following order:

1. Data Analysis
2. Data Cleaning
3. Profit Prediction

## 🚀 Future Enhancements

- Store cleaned data in MySQL.
- Perform advanced SQL business analysis.
- Connect MySQL with Power BI.
- Develop interactive sales and profitability dashboards.
- Integrate Machine Learning predictions into Power BI.

## 👩‍💻 Author

**Anjani Gaddala**

Aspiring Data Analyst | Machine Learning Enthusiast

Skills: Python | SQL | Excel | Power BI | Pandas | NumPy | Machine Learning

---

⭐ If you find this project interesting, feel free to explore the repository!
