# karhutla-sentiment-analysis

**Sentiment Analysis of Forest and Land Fire Comments on Platform 𝕏 Using InSet–SentiWords_ID Agreement-Based Weak Supervision and IndoBERT**

## Overview

This repository contains the datasets, source code, and experimental results of a sentiment analysis study on public comments concerning forest and land fires (*kebakaran hutan dan lahan* or *karhutla*) on Platform 𝕏, covering data collection, data selection, data preprocessing, weak supervision-based sentiment labeling, label agreement analysis, and IndoBERT model evaluation.

This study implements a weak supervision approach using two Indonesian sentiment lexicons, InSet and SentiWords_ID. A label agreement mechanism is applied to compare sentiment labels generated independently by both lexicons. Comments with matching positive and negative labels are subsequently used to construct the training dataset for IndoBERT fine-tuning.

The main objective is to investigate the agreement between InSet and SentiWords_ID and evaluate the performance of IndoBERT in classifying forest and land fire-related comments into positive and negative sentiment categories.

## Research Objectives

The objectives of this study are:

1. To collect, select, and preprocess public comments concerning forest and land fires on Platform 𝕏.
2. To generate sentiment labels using the InSet and SentiWords_ID lexicons through a weak supervision approach.
3. To compare the labeling results of both lexicons using a label agreement mechanism.
4. To construct a binary sentiment classification dataset using the agreed positive and negative labels.
5. To implement and evaluate IndoBERT for sentiment classification.

## Dataset

### Data Source

The dataset consists of public comments concerning forest and land fires collected from Platform 𝕏 through web scraping using Tweet Harvest in Google Colab.

Three search keywords were used:

- `karhutla`
- `kebakaran hutan`
- `kebakaran lahan`

The observation period covered August 1 to November 30, 2026.

### Source Dataset Summary

| Search Keyword | Number of Records |
|---|---:|
| karhutla | 2,122 |
| kebakaran hutan | 1,753 |
| kebakaran lahan | 647 |
| **Total** | **4,522** |

### Data Selection

The collected comments underwent the following selection stages:

| Selection Stage | Number of Comments |
|---|---:|
| Initially collected comments | 4,522 |
| After observation-period selection | 4,502 |
| After duplicate removal based on ID | 3,926 |
| After Indonesian-language selection | 3,874 |

A total of 3,874 comments met the data selection criteria and were used for subsequent preprocessing.

### Data Preprocessing

The preprocessing stage consisted of the following steps:

1. HTML decoding
2. Case folding
3. URL removal
4. Mention removal
5. Hashtag normalization
6. Slang normalization
7. Whitespace normalization
8. Duplicate removal based on identical preprocessed text

After preprocessing, 3,844 comments remained for sentiment labeling.

## Methodology

The research workflow consists of the following stages:

1. Data collection
2. Data selection
3. Data preprocessing
4. Weak supervision-based sentiment labeling using InSet and SentiWords_ID
5. Label agreement analysis
6. Data splitting and class imbalance handling
7. IndoBERT implementation and fine-tuning
8. Model evaluation

### 1. Weak Supervision-Based Sentiment Labeling

Sentiment labeling was performed using two Indonesian sentiment lexicons:

- **InSet:** An Indonesian sentiment lexicon containing positive and negative words with their respective polarity weights.
- **SentiWords_ID:** An Indonesian sentiment lexicon used as an independent supervision source.

Each lexicon generated sentiment labels independently based on the polarity scores of matched words in the preprocessed comments. Comments were categorized as positive, negative, or neutral according to their total sentiment scores.

### 2. Label Agreement Mechanism

The labeling results from InSet and SentiWords_ID were compared for each comment.

The agreement mechanism produced four sentiment categories:

- **Positive:** Both lexicons assigned a positive label.
- **Negative:** Both lexicons assigned a negative label.
- **Neutral:** Both lexicons assigned a neutral label.
- **Abstain:** The two lexicons produced different sentiment labels.

Only comments with agreed positive and negative labels were selected for binary sentiment classification. Neutral and abstain comments were excluded from the IndoBERT training targets.

### 3. Data Splitting and Class Imbalance Handling

The agreed positive and negative comments were used to construct a binary sentiment classification dataset.

The dataset was divided into training and testing sets using an 80:20 stratified split with a random seed of 42.

Class imbalance was handled using class weighting with the balanced scheme during model training.

### 4. IndoBERT Implementation

The study used the pretrained `indobenchmark/indobert-base-p1` model for binary sentiment classification.

IndoBERT was fine-tuned using the training dataset, while the testing dataset was used to evaluate model performance.

## Experimental Results

### 1. Sentiment Labeling Results

After preprocessing, 3,844 comments were independently labeled using InSet and SentiWords_ID.

**InSet**

| Sentiment | Number | Percentage |
|---|---:|---:|
| Negative | 3,218 | 83.71% |
| Positive | 515 | 13.40% |
| Neutral | 111 | 2.89% |
| **Total** | **3,844** | **100%** |

**SentiWords_ID**

| Sentiment | Number | Percentage |
|---|---:|---:|
| Negative | 1,976 | 51.40% |
| Positive | 1,093 | 28.43% |
| Neutral | 775 | 20.16% |
| **Total** | **3,844** | **100%** |

### 2. Label Agreement Results

The comparison between InSet and SentiWords_ID produced the following results:

| Category | Number | Percentage |
|---|---:|---:|
| Agreement | 1,986 | 51.66% |
| Disagreement (Abstain) | 1,858 | 48.34% |
| **Total** | **3,844** | **100%** |

**Cohen's Kappa:** 0.0806

The agreed labels were distributed as follows:

| Sentiment Category | Number |
|---|---:|
| Negative | 1,789 |
| Positive | 147 |
| Neutral | 50 |
| Abstain | 1,858 |
| **Total** | **3,844** |

### 3. IndoBERT Dataset

Only the agreed positive and negative comments were selected for binary sentiment classification.

| Sentiment | Number |
|---|---:|
| Negative | 1,789 |
| Positive | 147 |
| **Total** | **1,936** |

The dataset was divided into training and testing sets using stratified sampling.

| Dataset | Negative | Positive | Total |
|---|---:|---:|---:|
| Training | 1,430 | 118 | 1,548 |
| Testing | 359 | 29 | 388 |
| **Total** | **1,789** | **147** | **1,936** |

**Class Weights**

| Sentiment | Class Weight |
|---|---:|
| Negative | 0.5413 |
| Positive | 6.5593 |

### 4. Model Evaluation

**Classification Report**

| Sentiment Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Negative | 96.89% | 95.54% | 96.21% | 359 |
| Positive | 52.94% | 62.07% | 57.14% | 29 |
| **Accuracy** | | | **93.04%** | **388** |

**Confusion Matrix**

| Actual / Predicted | Negative | Positive |
|---|---:|---:|
| Negative | 343 | 16 |
| Positive | 11 | 18 |

