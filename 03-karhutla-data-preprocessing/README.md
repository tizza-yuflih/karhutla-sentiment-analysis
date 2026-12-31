# Karhutla Data Preprocessing

This directory contains the Python notebook and datasets used in the data preprocessing stage of the forest fire and land fire sentiment analysis research.

The preprocessing stage uses the final selected dataset generated from the previous dataset selection stage as its initial input.

## Files

| File | Description |
|---|---|
| `03_Karhutla_Data_Preprocessing.ipynb` | Python notebook containing the complete text preprocessing procedures. |
| `KARHUTLA_DATA_SELECTED_AUGUST_NOVEMBER_2026.csv` | Initial dataset obtained from the dataset selection stage, used as input for preprocessing. |
| `karhutla_PREPROCESSED_FINAL_3844.csv` | Final preprocessed dataset containing 3,844 records. |
| `duplicate_removal_audit_30.csv` | Audit file containing 30 duplicate records removed during the preprocessing process, including their retained record IDs. |

## Preprocessing Stages

Eight preprocessing stages are applied sequentially to the `full_text` column:

1. **HTML Decoding:** Converts HTML entities into their corresponding characters.
2. **Case Folding:** Converts all text into lowercase.
3. **URL Removal:** Removes URLs from the text while retaining trailing punctuation.
4. **Mention Removal:** Removes account mentions such as `@username`.
5. **Hashtag Normalization:** Removes the hashtag symbol while retaining the associated words.
6. **Slang Normalization:** Replaces selected Indonesian slang words with their normalized forms using a predefined dictionary.
7. **Whitespace Normalization:** Removes unnecessary spaces, tabs, and line breaks.
8. **Duplicate Removal:** Removes duplicate preprocessed texts while retaining the earliest record based on `created_at`.

Each preprocessing stage produces a separate output column to maintain process traceability.

## Validation and Audit

The preprocessing notebook performs several validation procedures, including:

- Checking the required dataset columns.
- Verifying the removal of URLs, mentions, and hashtag symbols.
- Checking lowercase text and whitespace normalization.
- Verifying unique post IDs and preprocessed texts.
- Tracking one selected sample comment across all preprocessing stages.
- Recording duplicate removal results for auditing.

## Output

The final output is `karhutla_PREPROCESSED_FINAL_3844.csv`, containing 3,844 preprocessed records.

A total of 30 duplicate records are documented in `duplicate_removal_audit_30.csv`.

The final preprocessed dataset is used as input for the subsequent sentiment labeling and IndoBERT modeling stage.

## Workflow

**Dataset Selection → Karhutla Data Preprocessing → Sentiment Labeling and IndoBERT Modeling**
