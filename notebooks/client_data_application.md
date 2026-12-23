# Applying XGBoost to Client Data

## Project Overview

This project applies the final machine-learning method selected in SS2 to newly received client data.

The selected method is **XGBoost**, a gradient-boosted decision-tree classifier. XGBoost was selected in SS2 because it achieved the strongest overall performance when compared with Logistic Regression, particularly for recall, ROC-AUC, precision-recall AUC and probability accuracy.

The objective of this notebook is to predict whether an ordered product will be returned using information relating to:

- Orders and transactions
- Product characteristics
- Customer clickstream and search behaviour
- Marketplace seller performance
- Planned delivery and logistics information

The target variable is `returned`, where:

- `0` means that the item was not returned.
- `1` means that the item was returned.

## Related Notebook

The complete client-data modelling process is implemented in:

`08_xgboost_application.ipynb`

The notebook contains the following clearly labelled assessment sections:

1. Dataset Loading
2. Dataset Preprocessing
3. Model Training
4. Model Validation
5. Results Visualisation

## Client Datasets

The client supplied the following six CSV files:

- `1_orders_transactions.csv`
- `2_product_catalogue.csv`
- `3_returns.csv`
- `4_clickstream_search.csv`
- `5_seller_performance.csv`
- `6_delivery_logistics.csv`

The files contain structured tabular data and are provided in CSV format. CSV is appropriate because the files can be loaded into pandas and joined using shared identifiers.

### Client Data Application Workflow

The final XGBoost methodology developed in SS2 was applied to the client data using the following workflow:

```text
Client Data Sources
│
├── Orders & Transactions
├── Product Catalogue
├── Product Returns
├── Clickstream & Search Behaviour
├── Seller Performance
└── Delivery & Logistics
        │
        ▼
Dataset Loading
        │
        ▼
Data Cleaning & Validation
- Missing-value checks
- Duplicate-record checks
- Data consistency validation
        │
        ▼
Clickstream Aggregation
- Aggregate multiple clickstream events
- Restore one row per order item
        │
        ▼
Dataset Integration
- Merge the six datasets
- Create a unified order-item dataset
        │
        ▼
Feature Engineering
- Product features
- Customer-behaviour features
- Seller-performance features
- Delivery features
        │
        ▼
Leakage Prevention
- Remove return dates
- Remove return reasons
- Remove refund information
- Remove actual delivery outcomes
- Remove post-return variables
        │
        ▼
Final Modelling Dataset
        │
        ▼
XGBoost Model Training
        │
        ▼
Validation & Evaluation
- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- PR-AUC
        │
        ▼
Feature Importance Analysis
        │
        ▼
Business Insights & Recommendations
```

### Business and Data Science Value

The final workflow transforms raw client data into return-risk predictions and actionable business insights.

The outputs support:
- Customers through improved purchasing guidance
- Customer-service teams through proactive support opportunities
- Marketplace sellers through performance monitoring
- Product and inventory managers through improved product and stock decisions
- Fulfilment and logistics teams through reduced reverse-logistics costs
- Senior decision-makers through data-driven operational planning

From a data-science perspective, the workflow also creates a foundation for future model improvement through:
- Hyperparameter optimisation
- Probability calibration
- Temporal cross-validation
- SHAP-based explainability
- Feature-stability analysis
- Data-drift monitoring
- Periodic model retraining
