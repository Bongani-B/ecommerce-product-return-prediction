# Notebooks

This folder contains the Jupyter notebooks used to preprocess the data, engineer predictive features, train the two machine-learning models, evaluate model performance and perform inference.

## Notebook execution order

The notebooks must be run in the following order:

### 1. Data preprocessing

`01_preprocessing.ipynb`

This notebook:

- Loads the seven TheLook eCommerce CSV files.
- Cleans and validates the source data.
- Removes duplicate and invalid records.
- Creates the binary `is_returned` target.
- Joins the customer, order, product, inventory and distribution-centre tables.
- Cleans the clickstream events.
- Removes variables that could cause target leakage.

Outputs:

- `datasets/interim/return_prediction_base.csv`
- `datasets/interim/events_clean.csv`

For detailed instructions, see:

../01_Preprocessing.MD

### 2. Feature engineering

`02_feature_engineering.ipynb`

This notebook:

- Creates date and time features.
- Creates customer-history features.
- Creates order and basket features.
- Creates product, category and brand return-history features.
- Creates pricing, discount and margin features.
- Creates inventory and distribution-centre features.
- Aggregates historical clickstream activity.
- Integrates clickstream features without duplicating order-item records.

Output:

- `datasets/processed/return_prediction_features.csv`

For detailed instructions, see:

../02_FeatureEngineering.MD

### 3. Model 1: Logistic Regression

`03_model1_logistic_regression.ipynb`

This notebook:

- Creates chronological training, validation and testing sets.
- Imputes missing values.
- Scales numerical variables.
- Encodes categorical variables.
- Compares Logistic Regression regularisation values.
- Selects a classification threshold using validation data.
- Evaluates the model on the test data.
- Saves the trained pipeline and evaluation results.
- Demonstrates inference on new observations.

For detailed instructions, see:

../03_Model1.MD

### 4. Model 2: XGBoost

`04_model2_xgboost.ipynb`

This notebook:

- Creates chronological training, validation and testing sets.
- Imputes missing values.
- Encodes categorical variables.
- Calculates a class-imbalance weight.
- Compares multiple XGBoost parameter configurations.
- Selects a classification threshold using validation data.
- Evaluates the selected model on the test data.
- Extracts feature-importance values.
- Saves the trained pipeline and evaluation results.
- Demonstrates inference on new observations.

For detailed instructions, see:

../04_Model2.MD

### 5. Model 1 Performance: Logistic Regression

`05_model1_performance.ipynb`

This notebook:

- Loads the Logistic Regression test predictions.
- Calculates accuracy, balanced accuracy, precision, recall and F1-score.
- Calculates ROC-AUC and precision-recall AUC.
- Calculates the Brier score for probability accuracy.
- Generates the classification report and confusion statistics.
- Uses 1,000 bootstrap samples to calculate 95% confidence intervals.
- Evaluates probability calibration.
- Generates the confusion matrix, ROC curve, precision-recall curve and calibration plot.
- Saves the detailed performance results.

Inputs:

- `experimental_results/model1/model1_test_predictions.csv`

Outputs:

- `experimental_results/model1/model1_performance_metrics.csv`
- `experimental_results/model1/model1_confidence_intervals.csv`
- `experimental_results/model1/model1_classification_report.csv`
- `experimental_results/model1/model1_confusion_statistics.csv`
- `experimental_results/model1/model1_calibration_results.csv`

For detailed instructions and interpretation, see:

../05_Model1Performance.MD

### 6. Model 2 Performance: XGBoost

`06_model2_performance.ipynb`

This notebook:

- Loads the XGBoost test predictions.
- Calculates accuracy, balanced accuracy, precision, recall and F1-score.
- Calculates ROC-AUC and precision-recall AUC.
- Calculates the Brier score for probability accuracy.
- Generates the classification report and confusion statistics.
- Uses 1,000 bootstrap samples to calculate 95% confidence intervals.
- Evaluates probability calibration.
- Generates the confusion matrix, ROC curve, precision-recall curve and calibration plot.
- Saves the detailed performance results.

Inputs:

- `experimental_results/model2/model2_test_predictions.csv`

Outputs:

- `experimental_results/model2/model2_performance_metrics.csv`
- `experimental_results/model2/model2_confidence_intervals.csv`
- `experimental_results/model2/model2_classification_report.csv`
- `experimental_results/model2/model2_confusion_statistics.csv`
- `experimental_results/model2/model2_calibration_results.csv`

For detailed instructions and interpretation, see:

../06_Model2Performance.MD

### 7. Model Comparison

`07_model_comparison.ipynb`

This notebook:

- Loads the Logistic Regression and XGBoost test predictions.
- Aligns both model outputs using `order_item_id`.
- Confirms that both models are evaluated using the same test observations.
- Compares accuracy, balanced accuracy, precision, recall and F1-score.
- Compares ROC-AUC, precision-recall AUC and Brier score.
- Generates combined ROC and precision-recall curves.
- Performs McNemar’s exact test.
- Uses 1,000 paired bootstrap samples to compare metric differences.
- Calculates 95% confidence intervals for the differences between the models.
- Identifies statistically significant performance differences.
- Produces the final model recommendation.
- Saves the comparison results and visualisations.

Inputs:

- `experimental_results/model1/model1_test_predictions.csv`
- `experimental_results/model2/model2_test_predictions.csv`

Outputs:

- `experimental_results/comparison/model_comparison_metrics.csv`
- `experimental_results/comparison/paired_bootstrap_results.csv`
- `experimental_results/comparison/statistical_comparison_results.csv`
- `experimental_results/comparison/mcnemar_test_results.csv`
- `experimental_results/comparison/aligned_model_predictions.csv`

For detailed comparison results and the final recommendation, see:

../07_Comparison.MD

## 8. Client Data Application Workflow

### 08_SS3_PartB.ipynb

This notebook applies the final XGBoost methodology to the client's relational data extracts and evaluates performance on previously unseen client transactions.

This notebook:

- Loads the six client data sources:
  - Orders and transactions
  - Product catalogue
  - Product returns
  - Clickstream and search behaviour
  - Marketplace seller performance
  - Delivery and logistics
- Integrates the datasets using **order_item_id** as the unit of analysis.
- Performs data cleaning and validation checks.
- Aggregates clickstream events to ensure one row per order item.
- Engineers the client-specific predictor variables required by the final model.
- Removes variables that could introduce target leakage, including:
  - Return dates
  - Return reasons
  - Refund information
  - Actual delivery outcomes
  - Actual delivery dates
  - Direct identifiers
- Creates the final modelling dataset.
- Applies the selected XGBoost preprocessing and modelling pipeline.
- Generates return-risk predictions for client order items.
- Evaluates model performance on the unseen client dataset.
- Calculates:
  - Accuracy
  - Balanced accuracy
  - Precision
  - Recall
  - F1-score
  - ROC-AUC
  - PR-AUC
- Extracts the most important predictors influencing return risk.
- Produces business-focused insights and recommendations.
- Identifies opportunities for operational intervention and future model improvement.

### Client Workflow Summary

```text
Client Data Sources
│
├── Orders & Transactions
├── Product Catalogue
├── Product Returns
├── Clickstream & Search
├── Seller Performance
└── Delivery & Logistics
        │
        ▼
Data Cleaning & Validation
        │
        ▼
Clickstream Aggregation
        │
        ▼
Feature Engineering
        │
        ▼
Leakage Prevention
        │
        ▼
Client Modelling Dataset
        │
        ▼
XGBoost Prediction Pipeline
        │
        ▼
Model Evaluation
        │
        ▼
Business Interpretation
        │
        ▼
Recommendations & Deployment Considerations
```

### Outputs

- `ss3_test_predictions.csv`
- `ss3_model_metrics.csv`
- `ss3_feature_importance.csv`
- `business_recommendations.md`

### Key Outcome

The final SS3 workflow demonstrates how the selected XGBoost return-prediction model can be applied to real client operational data. The workflow transforms raw relational data extracts into actionable return-risk predictions and business recommendations. The results support customer-service teams, marketplace sellers, product and inventory managers, fulfilment and logistics teams, senior decision-makers, and future data science model development activities.

### Stakeholder Value

- **Customers:** Improved purchasing guidance and reduced likelihood of unsuitable purchases.
- **Customer-Service Teams:** Early identification of high-risk return cases and proactive support opportunities.
- **Marketplace Sellers:** Improved 
