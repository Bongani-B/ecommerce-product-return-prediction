# Raw Data
## Dataset Setup

The project uses the public Looker eCommerce dataset.

Download the following CSV files and place them in the same folder as
`01_preprocessing.ipynb`:

- distribution_centers.csv
- inventory_items.csv
- order_items.csv
- orders.csv
- products.csv
- users.csv

The below raw CSV file is excluded from GitHub because of its size.
- events.csv
However it can be downloaded at https://stadiomultiversity.sharepoint.com/:f:/s/STADIOalotProject/IgCFd3s90jcbQpRz9yg9_GxGAfYUdkwVfcVwsfiL0EGKgn0?e=p7yTr6  

After downloading the files:

1. Run `01_preprocessing.ipynb`.
2. The notebook will create:
   - `interim/return_prediction_base.csv`
   - `interim/events_clean.csv`
3. Run `02_feature_engineering.ipynb`.
4. The notebook will create:
   - `processed/return_prediction_features.csv`

The model notebooks require the processed feature file.
