# Visualisation

This folder contains the figures generated during the evaluation and comparison of the Logistic Regression and XGBoost models.

## Model 1 visualisations

The Model 1 folder contains the Logistic Regression figures.

### model1\_confusion\_matrix.png

Shows the number of:
- True negatives
- False positives
- False negatives
- True positives

### model1\_roc\_curve.png

Shows the relationship between the true-positive rate and false-positive rate across different classification thresholds.

### model1\_precision\_recall\_curve.png

Shows the trade-off between precision and recall. This visualisation is useful when the returned and non-returned classes are not equally represented.

### model1\_calibration\_plot.png

Compares the predicted return probabilities with the actual observed return rates.

## Model 2 visualisations

The Model 2 folder contains the XGBoost figures.

### model2\_confusion\_matrix.png

Shows the correctly and incorrectly classified returned and non-returned items.

### model2\_roc\_curve.png

Shows the ability of XGBoost to distinguish between returned and non-returned items across different thresholds.

### model2\_precision\_recall\_curve.png

Shows the precision-recall trade-off for XGBoost.

### model2\_calibration\_plot.png

Compares the XGBoost predicted probabilities with the actual return rates.

### model2\_feature\_importance.png

Shows the predictors that contributed most strongly to the XGBoost predictions.
Feature importance represents predictive contribution and does not establish causation.

## Comparison visualisations

The comparison folder contains figures that compare Logistic Regression and XGBoost directly.

### model\_comparison\_chart.png

Compares the main performance metrics of both models.

### combined\_roc\_curves.png

Displays the ROC curves of both models on the same graph.

### combined\_precision\_recall\_curves.png

Displays the precision-recall curves of both models on the same graph.

## Related notebooks

The figures are created by the following notebooks:
- 05\_model1\_performance.ipynb
- 06\_model2\_performance.ipynb
- 07\_model\_comparison.ipynb

## Recreating the visualisations

Run the notebooks in numerical order, starting with preprocessing and ending with model comparison.

The performance and comparison notebooks will automatically recreate the figures in the appropriate visualisation folders.
