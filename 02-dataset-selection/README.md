# 02 Dataset Selection

This directory contains the notebook and dataset used in the dataset selection stage of the forest fire and land fire sentiment analysis research.

## Files

| File | Description |
|---|---|
| `02_Dataset_Selection.ipynb` | Python notebook used to perform dataset selection and validation. |
| `KARHUTLA_DATA_SELECTED_AUGUST_NOVEMBER_2026.csv` | Final selected dataset used as input for the next preprocessing stage. |

## Dataset Selection Process

The dataset was collected using three search keywords:
- `karhutla`
- `kebakaran hutan`
- `kebakaran lahan`

The selection process consists of:

1. Loading the combined dataset.
2. Validating the observation period and selecting posts published between August 1 and November 30, 2026.
3. Identifying and removing duplicate posts based on `id_str`.
4. Selecting Indonesian-language posts using `lang == 'in'`.
5. Saving the final selected dataset in CSV format.

## Output

The main output is `KARHUTLA_DATA_SELECTED_AUGUST_NOVEMBER_2026.csv`, which contains the selected Indonesian-language posts and is used in the subsequent data preprocessing stage.
