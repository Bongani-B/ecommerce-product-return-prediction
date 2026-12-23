# Interim Data

This folder stores cleaned intermediate datasets created by the preprocessing notebook:

`01_preprocessing.ipynb`

## Expected files

After running the preprocessing notebook, this folder should contain:

- `return_prediction_base.csv`
- `events_clean.csv`

## Omitted file

The `events_clean.csv` file is excluded from the GitHub repository because its size exceeds GitHub's standard file-size limit.

To recreate the file:

1. Download `events.csv`.
2. Place `events.csv` in the `datasets/raw/` folder.
3. Run `01_preprocessing.ipynb`.
4. Locate the generated `events_clean.csv` file.
5. Place or save `events_clean.csv` in this `datasets/interim/` folder.

The feature-engineering notebook, `02_feature_engineering.ipynb`, requires `events_clean.csv` to create clickstream features.

Do not run the feature-engineering notebook until both expected files are available in this folder.
