# Dataset Selection

This directory contains the Python notebook and datasets used in the dataset selection stage of the forest fire and land fire sentiment analysis research.

The initial dataset was obtained from the dataset combination stage, which merged three keyword-based datasets collected from Platform X.

## Files

| File | Description |
|---|---|
| `02_Dataset_Selection.ipynb` | Python notebook used to perform dataset selection and validation. |
| `KARHUTLA_COMBINED_AUGUST_NOVEMBER_2026.csv` | Initial combined dataset obtained from the previous data scraping and dataset combination stage, used as input for the selection process. |
| `KARHUTLA_DATA_SELECTED_AUGUST_NOVEMBER_2026.csv` | Final selected dataset generated after completing the dataset selection process. |

## Dataset Selection Process

The dataset selection process consists of the following stages:

1. **Dataset Loading:** Loading the initial combined dataset generated from the three keyword-based scraping datasets.
2. **Date Range Validation:** Selecting posts published within the observation period from August 1 to November 30, 2026.
3. **Duplicate Removal:** Identifying and removing duplicate posts based on the `id_str` attribute.
4. **Language Filtering:** Selecting Indonesian-language posts using the `lang == 'in'` condition.
5. **Dataset Export:** Saving the final selected dataset in CSV format for the subsequent preprocessing stage.

## Output

The main output of this stage is `KARHUTLA_DATA_SELECTED_AUGUST_NOVEMBER_2026.csv`, which contains the selected Indonesian-language posts and serves as the input dataset for the data preprocessing stage.

## Workflow

The dataset selection stage follows the previous dataset combination stage and precedes the data preprocessing stage.

**Dataset Combination → Dataset Selection → Data Preprocessing**
