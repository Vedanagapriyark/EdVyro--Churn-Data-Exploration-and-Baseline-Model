# PageLeaf Churn: Baseline Model

## What this is

This project explores customer subscription data from PageLeaf, a fictional e-book subscription platform, to identify patterns associated with customer churn. The dataset contains 800 customer records with information about subscription plans, reading activity, login behaviour, and customer engagement. Using Python and Scikit-learn, a Logistic Regression classification model is developed to predict whether a customer is likely to cancel their subscription. The model's performance is compared against a baseline model that always predicts "not churned".

## Results on the 20% test set

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Always "not churned" | 69.38% |	0.00%	| 0.00%
| Logistic Regression | 74.38%	|60.00%	| 48.98%

**Confusion Matrix:**

<img width="666" height="453" alt="image" src="https://github.com/user-attachments/assets/1e8311e0-3eca-412e-b32a-e00fc9937711" />


## How I prepared the data

- **Missing values:** Identified missing values in `avg_session_min` and `app_rating`. Filled missing numerical values using the median to retain customer records.
- **Feature selection:** Removed `customer_id` because it is an identifier and does not provide meaningful predictive information. Separated `churned` as the target variable.
- **Categorical encoding:** Used One-Hot Encoding with Pandas `get_dummies()` to convert text columns such as region, plan, autopay, and discount_used into numerical features.
- **Train-test split:** Divided the dataset into 80% training data and 20% testing data using `stratify=y` and `random_state=42` to maintain class proportions and ensure reproducibility.

## What I learned

- Exploratory Data Analysis helps identify patterns and relationships between customer behaviour and subscription cancellations.
- Data preprocessing techniques such as handling missing values and One-Hot Encoding are essential before training a Machine Learning model.
- Accuracy alone does not tell the complete story. Precision, recall, and the confusion matrix help evaluate how effectively a model identifies customers who are likely to churn.

## How to run

1. Clone or download this repository.
2. Open `notebooks/01_baseline_starter.ipynb` in Jupyter Notebook or Google Colab.
3. Ensure the dataset is available at the path expected by the notebook.
4. Install the required dependencies if running locally.
5. Run all cells sequentially to reproduce the data exploration, preprocessing, model training, and evaluation.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab / Jupyter Notebook

## Internship Details

- **Organisation:** EdVyro
- **Domain:** Artificial Intelligence and Machine Learning
- **Task:** Churn Data Exploration and Baseline Model
