# E-Commerce Product Return Prediction Using Machine Learning

### An End-to-End Data Science Project Using Logistic Regression and XGBoost

**Project:** E-Commerce Product Return Prediction Using Machine Learning  
**Domain:** E-Commerce | Predictive Analytics | Machine Learning  
**Programming Language:** Python  
**Models:** Logistic Regression | XGBoost

---

## 1. Project Overview

Product returns present significant financial and operational challenges for e-commerce businesses, particularly within apparel and footwear categories.

This project investigates the application of machine learning to predict whether an apparel or footwear item is likely to be returned before order fulfilment.

Two supervised classification algorithms, **Logistic Regression and XGBoost**, were developed and evaluated using experimental e-commerce data. Following statistical model comparison, XGBoost was selected as the preferred modelling approach and subsequently applied to operational client datasets.

The project demonstrates an end-to-end Data Science workflow involving data preprocessing, feature engineering, predictive modelling, statistical evaluation, and business decision support.

## 2. Business Problem and Objectives

Product returns increase reverse-logistics, inspection, refund, inventory management, and customer-service costs.

The central research question was:

> Can historical customer, product, order, seller, and behavioural information predict whether an apparel or footwear item will be returned before fulfilment?

**Project objectives:**

1. Prepare and integrate e-commerce datasets for predictive analysis.
2. Develop Logistic Regression and XGBoost classification models.
3. Evaluate and statistically compare model performance.
4. Apply the selected modelling approach to client data.
5. Generate actionable insights to support return-risk management.

## 3. Technologies and Skills

| Category | Technologies and Methods |
|---|---|
| Programming | Python |
| Development | Jupyter Notebook |
| Data Processing | Data cleaning, integration, transformation |
| Feature Engineering | Predictive feature construction |
| Machine Learning | Logistic Regression, XGBoost |
| Evaluation | Accuracy, Precision, Recall, F1-score, ROC-AUC, PR-AUC |
| Statistical Analysis | Model performance comparison |
| Validation | Chronological train-validation-test splitting |
| Version Control | Git, GitHub |

## 4. Methodology

The project consisted of two principal phases.

### Phase 1: Experimental Model Development

Experimental e-commerce data was used to develop and compare two classification approaches.

The workflow included:

1. Data preprocessing and exploratory analysis.
2. Feature engineering and dataset preparation.
3. Logistic Regression model development.
4. XGBoost model development.
5. Model evaluation and statistical comparison.
6. Selection of the preferred modelling approach.

XGBoost was selected based on its predictive performance and suitability for identifying potential product returns.

### Phase 2: Client Data Application

The selected XGBoost methodology was applied to six operational data sources:

- Orders and transactions
- Product catalogue
- Product returns
- Clickstream and search behaviour
- Seller performance
- Delivery and logistics

Data preparation included cleaning, integration, clickstream aggregation, feature engineering, and target-leakage prevention.

The client dataset was divided chronologically into training (70%), validation (15%), and testing (15%) subsets to assess performance on later observations.

## 5. Results and Key Findings

### Model Evaluation

The experimental comparison supported the selection of XGBoost over Logistic Regression.

On unseen client data, XGBoost demonstrated strong recall but comparatively low precision.

This indicates that the model identified a substantial proportion of actual returns while also incorrectly flagging many non-returned items.

The findings highlight the importance of balancing return detection against the operational costs of unnecessary interventions.

**Key conclusion:** The model is better suited to a controlled decision-support pilot than immediate automated deployment.

### Exploratory Insights

Exploratory analysis identified variation in return rates across product subcategories, with footwear products featuring prominently among higher-return categories.

These findings suggest opportunities to improve product descriptions, sizing guidance, and seller listing quality.

However, predictive associations should not be interpreted as causal relationships.

## 6. Business Recommendations

The project identified opportunities for applying predictive analytics to operational decision-making:

- **Product Management:** Improve sizing information and investigate products associated with elevated return risk.
- **Marketplace Sellers:** Review product listing quality and seller-related risk patterns.
- **Customer Experience:** Provide targeted guidance to customers purchasing potentially high-risk products.
- **Operations and Logistics:** Investigate opportunities to reduce avoidable reverse-logistics costs.
- **Management:** Monitor predictive performance and evaluate interventions against measurable business outcomes.

Risk-based interventions should be proportionate and supported by ongoing model evaluation.

## 7. Repository Structure

```text
ecommerce-product-return-prediction/
│
├── datasets/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_logistic_regression.ipynb
│   ├── 04_xgboost_model.ipynb
│   ├── 05_logistic_regression_performance.ipynb
│   ├── 06_xgboost_performance.ipynb
│   ├── 07_model_comparison.ipynb
│   └── 08_client_data_application.ipynb
│
├── models/
├── results/
├── visualisation/
├── documentation/
│
├── README.md
├── requirements.txt
└── .gitignore
```

### Technical Documentation

The project notebooks document the analytical workflow:

- notebooks/01_data_preprocessing.ipynb
- notebooks/02_feature_engineering.ipynb
- notebooks/03_logistic_regression.ipynb
- notebooks/04_xgboost_model.ipynb
- notebooks/05_logistic_regression_performance.ipynb
- notebooks/06_xgboost_performance.ipynb
- notebooks/07_model_comparison.ipynb
- notebooks/08_client_data_application.ipynb

## 8. Reproducibility and Data Availability

The repository documents the analytical workflow, modelling methodology, and evaluation results.

Reproducing the complete analysis requires access to the relevant datasets and compatible Python dependencies.

Certain client datasets may be excluded from public distribution because of confidentiality and data-sharing restrictions.

Where source data cannot be shared, methodology documentation and non-sensitive analytical outputs are provided where available.

## 9. Limitations and Future Improvements

The principal limitations include data quality dependencies, potential model generalisation challenges, and the trade-off between recall and precision.

Future improvements could include:

- Probability calibration and threshold optimisation
- SHAP-based explainability
- Temporal cross-validation
- Data-drift monitoring
- Automated model retraining

These enhancements could improve model reliability and operational suitability.

## 10. Conclusion

This project demonstrates the practical application of machine learning to an e-commerce business challenge.

Through data preparation, predictive modelling, statistical comparison, and client-data application, the study developed an analytical approach for identifying potential product returns before fulfilment.

The findings demonstrate how predictive analytics can support targeted business interventions while emphasising the importance of model validation, interpretability, and responsible implementation.

---

## Author

**Bongani Baloyi**  
Data Science Graduate | STADIO Higher Education

**GitHub:** https://github.com/Bongani-B
