# Marketing Campaign Response Prediction & Customer Lifetime Value Modelling

## Project Overview

This project uses machine learning to help a direct-to-consumer retail
business improve its marketing campaign strategy. It addresses two
related business problems:

1.  **Campaign response prediction:** predict whether a customer is
    likely to respond to a marketing campaign.
2.  **Customer Lifetime Value (CLV) prediction:** estimate a customer's
    lifetime value so campaigns can prioritize valuable long-term
    customers rather than focusing only on immediate responses.

The project also examines data-quality issues, customer engagement,
contact frequency, discount sensitivity, and factors that may influence
campaign performance.

## Business Problem

The business runs campaigns across channels such as Email, SMS, Social
Media, and Push Notifications. Although engagement indicators may remain
steady, revenue attributable to campaigns can decline when customers
receive too many communications or when campaigns repeatedly target
customers without considering their long-term value.

The project develops a data-driven approach to identify likely
responders and estimate customer lifetime value. These predictions can
support more targeted campaigns and better allocation of marketing
resources.

## Project Objectives

-   Inspect and reconcile the customer-level marketing dataset.
-   Identify missing values, duplicate records, inconsistent category
    labels, invalid values, and numeric fields stored as text.
-   Clean and prepare data for machine learning.
-   Explore customer demographics, campaign engagement, spending, and
    response patterns.
-   Engineer and encode useful model features.
-   Train and compare classification models for `campaign_response`.
-   Train and compare regression models for `customer_lifetime_value`.
-   Tune model hyperparameters and assess model stability using
    cross-validation and different train/test splits.
-   Examine feature importance, model behaviour, class imbalance, and
    learning curves.
-   Translate model findings into practical campaign recommendations.

## Dataset

**Expected file:** `marketing_response_clv.csv`

Place the CSV file in the same directory as the Jupyter Notebook before
running it.

The notebook expects customer-level marketing and value information. The
project references fields such as:

-   `customer_id`
-   `campaign_type`
-   `age`
-   `total_spend_last_year`
-   `num_campaigns_received_last_year`
-   `avg_open_rate`
-   `avg_click_rate`
-   `discount_sensitivity_score`
-   `campaign_response`
-   `customer_lifetime_value`

The exact columns available and their values depend on the supplied CSV
file. The dataset was not included with the notebook, so
dataset-specific results and performance metrics are produced only after
the CSV is provided and the notebook is executed.

## Technologies & Libraries

-   **Language:** Python
-   **Environment:** Jupyter Notebook
-   **Data handling:** Pandas, NumPy
-   **Visualisation:** Matplotlib, Seaborn
-   **Machine learning:** Scikit-learn
-   **Model persistence:** Joblib

## Machine Learning Algorithms

### Classification --- Campaign Response

The target variable is `campaign_response`.

-   Logistic Regression
-   Decision Tree Classifier
-   Random Forest Classifier
-   K-Nearest Neighbours (KNN) Classifier
-   Gaussian Naive Bayes
-   Soft Voting Classifier ensemble

### Regression --- Customer Lifetime Value

The target variable is `customer_lifetime_value`.

-   Linear Regression
-   Decision Tree Regressor
-   Random Forest Regressor
-   K-Nearest Neighbours (KNN) Regressor

## Project Workflow

1.  **Environment setup:** import required libraries and set a
    reproducible random seed.
2.  **Data loading and inspection:** load the CSV and examine its
    structure, data types, memory usage, and summary statistics.
3.  **Data-quality audit:** check duplicates, missing values,
    inconsistent categories, invalid values, and unusual records.
4.  **Data cleaning:** standardize column names and categorical text,
    convert numeric values stored as text, handle missing values and
    outliers, and parse date fields where available.
5.  **Exploratory Data Analysis:** study individual feature
    distributions and relationships between customer attributes,
    campaign engagement, response, and lifetime value.
6.  **Feature engineering and encoding:** create useful features and
    convert categorical variables into model-ready representations.
7.  **Classification modelling:** train and compare models that predict
    campaign response.
8.  **Regression modelling:** train and compare models that estimate
    customer lifetime value.
9.  **Model improvement and validation:** perform hyperparameter tuning,
    cross-validation, class-imbalance checks, and robustness tests.
10. **Interpretability and business recommendations:** examine feature
    importance, partial dependence, learning curves, and model outputs
    to inform campaign decisions.

## Model Evaluation

Classification models are evaluated using metrics including:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   ROC-AUC, where applicable
-   Confusion matrix and classification report

Regression models are evaluated using:

-   Mean Absolute Error (MAE)
-   Mean Squared Error (MSE) / Root Mean Squared Error (RMSE)
-   R-squared (R²)

The notebook also includes cross-validation, hyperparameter tuning,
learning-curve analysis, and repeated train/test splits to assess model
stability. Actual scores should be taken from a successful run on the
project dataset; no performance values are claimed in this README.

## Repository Contents

A suggested project folder structure is:

``` text
marketing-ml-project/
├── marketing_ML_Project_QUESTIONS_SOLVED.ipynb
├── marketing_response_clv.csv
├── README.md
└── models/                         # Saved model files, if generated
```

Keep the dataset filename exactly as `marketing_response_clv.csv`, or
update the CSV path in the notebook if your file has a different name.

## Installation & Setup

### 1. Clone or download the project

Download the notebook and place it in your project folder.

### 2. Install dependencies

``` bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
```

### 3. Add the dataset

Copy `marketing_response_clv.csv` into the same folder as the notebook.

### 4. Launch Jupyter Notebook

``` bash
jupyter notebook
```

Open `marketing_ML_Project_QUESTIONS_SOLVED.ipynb` and run the cells
from top to bottom.

> **Important:** The notebook requires the CSV dataset. If the file is
> missing, the data-loading step raises a `FileNotFoundError`. The
> notebook contains completed solution cells, but model metrics, plots,
> and data-dependent conclusions must be generated by running it with
> the actual dataset.

## Expected Business Value

When trained and validated on suitable data, the project can help a
marketing team:

-   Identify customers who are more likely to respond to a campaign.
-   Prioritize customers based on predicted lifetime value.
-   Reduce unnecessary or excessive customer contact.
-   Understand which customer and engagement attributes are associated
    with campaign response.
-   Compare modelling approaches before selecting a model for further
    testing.
-   Make campaign planning more measurable and evidence-based.

Predictions should support, not replace, business judgement. Before
deployment, models should be checked for data leakage, bias,
calibration, drift, and performance on genuinely unseen data.

## Future Improvements

-   Validate the model using a time-based split to better reflect future
    campaign deployment.
-   Add campaign cost, margin, and incremental-lift information to
    measure profitability.
-   Test contact-frequency and channel interactions more rigorously.
-   Calibrate predicted probabilities and select decision thresholds
    using business costs.
-   Monitor model drift and retrain on a defined schedule.
-   Deploy the selected model through an API or marketing dashboard
    after proper validation.

## Project Status

The notebook contains solution code for all 102 project questions across
data preparation, exploratory analysis, classification, regression,
model evaluation, interpretability, robustness checks, and final
recommendations.

**Dataset-dependent execution is pending:** the source CSV was not
supplied with the notebook. Add the dataset and run the notebook to
generate the actual analysis outputs and metrics.

------------------------------------------------------------------------

**Project:** Marketing Campaign Response Prediction & Customer Lifetime
Value Modelling\
**Type:** Machine Learning / Data Analytics\
**Primary language:** Python
