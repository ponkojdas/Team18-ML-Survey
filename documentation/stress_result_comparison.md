# Stress Detection: Experimental Results and Research Comparison

## 1. Overview

This document presents the experimental results of our Stress Detection task using the Dreaddit dataset.

The objective is to classify social media text into two categories:

- **Class 0:** Non-Stress
- **Class 1:** Stress

We implemented and evaluated four machine learning models and compared their performance using standard classification metrics.

## 2. Dataset

**Dataset:** Dreaddit – A Reddit Dataset for Stress Analysis in Social Media.

The dataset contains Reddit posts with stress and non-stress labels.

| Dataset | Number of Samples |
|---|---:|
| Training Set | 2,838 |
| Testing Set | 715 |
| Total | 3,553 |

### Class Distribution

| Class | Training | Testing |
|---|---:|---:|
| Non-Stress (0) | 1,350 | 346 |
| Stress (1) | 1,488 | 369 |

## 3. Data Preprocessing

The following preprocessing steps were performed:

1. Loaded training and testing datasets.
2. Checked missing values and duplicate records.
3. Converted text into lowercase.
4. Removed URLs and HTML elements.
5. Removed unnecessary whitespace.
6. Extracted TF-IDF features for text-based models.
7. Selected numerical linguistic and social features for Gradient Boosting.

### TF-IDF Configuration

- Maximum Features: 5,000
- N-gram Range: (1, 2)
- Stop Words: English

## 4. Implemented Machine Learning Models

We implemented four machine learning algorithms:

1. Logistic Regression
2. Linear Support Vector Classifier (Linear SVC)
3. K-Nearest Neighbors (KNN)
4. Gradient Boosting Classifier

The first three models used TF-IDF text features. Gradient Boosting used 108 numerical linguistic and social features.

## 5. Experimental Results

The models were evaluated using Accuracy, Precision, Recall, and F1-score for the Stress class (Class 1).

| Model | Accuracy | Stress Precision | Stress Recall | Stress F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.21% | 69.02% | 76.69% | 72.66% |
| Linear SVC | 69.09% | 68.59% | 73.98% | 71.19% |
| KNN | 60.70% | 60.73% | 67.48% | 63.93% |
| Gradient Boosting | **74.27%** | **72.51%** | **80.76%** | **76.41%** |

### Best Performing Model

Gradient Boosting achieved the highest accuracy of **74.27%** and Stress F1-score of **76.41%** among our four experiments.

It also achieved the highest recall for the Stress class, indicating that it identified a larger proportion of actual stress-labelled test samples.

## 6. Model Performance Visualization

### Model Comparison

![Stress Model Comparison](../results/stress/stress_final_comparison.png)

This graph compares the performance of all four machine learning models.

### Feature Importance

![Stress Feature Importance](../results/stress/stress_feature_importance.png)

The Gradient Boosting model identified several important numerical features:

| Feature | Importance |
|---|---:|
| lex_liwc_Tone | 0.2141 |
| lex_liwc_i | 0.1045 |
| lex_liwc_negemo | 0.0956 |
| lex_liwc_Clout | 0.0926 |
| lex_liwc_focuspresent | 0.0446 |
| sentiment | 0.0387 |
| lex_dal_min_pleasantness | 0.0276 |
| lex_liwc_Dic | 0.0203 |
| lex_liwc_focuspast | 0.0186 |
| lex_liwc_function | 0.0152 |

These features represent different linguistic and emotional patterns in social media text.

Feature importance indicates predictive contribution within the trained model; it does not establish causation.

## 7. Comparison with Existing Research

We used the following research paper as a reference:

**Paper:** Dreaddit: A Reddit Dataset for Stress Analysis in Social Media.

**Authors:** Turcan and McKeown (2019).

The paper investigated stress detection using Reddit posts and evaluated multiple machine learning approaches.

One reported BERT-base result achieved an F1-score of **80.65%**.

### Performance Comparison

| Approach | Stress F1-score |
|---|---:|
| Our Logistic Regression | 72.66% |
| Our Linear SVC | 71.19% |
| Our KNN | 63.93% |
| Our Gradient Boosting | 76.41% |
| Dreaddit Paper – BERT-base | 80.65% |

The BERT-base result is 4.24 percentage points higher than our best Stress F1-score.

**Important:** This is a reference comparison, not a controlled head-to-head experiment. The original paper and our experiments use different feature representations and experimental configurations.

## 8. Limitations

1. Our experiments used a relatively small dataset.
2. We evaluated only four machine learning models.
3. The first three models used TF-IDF features, while Gradient Boosting used numerical linguistic and social features.
4. We did not implement BERT or other transformer-based models in this experiment.
5. Further hyperparameter tuning may improve performance.
6. Feature importance does not explain causal relationships.

## 9. Future Work

Future improvements may include:

- Implementing BERT-based stress classification.
- Experimenting with transformer-based language models.
- Combining TF-IDF and numerical linguistic features.
- Applying hyperparameter optimization.
- Evaluating models using cross-validation.
- Exploring explainable machine learning techniques.

## 10. Conclusion

This experiment evaluated four machine learning models for stress classification using the Dreaddit dataset.

Among the implemented models, Gradient Boosting achieved the best performance with 74.27% accuracy and a 76.41% F1-score for the Stress class.

The experimental results demonstrate the potential of linguistic and social features for stress-related text classification.

**Note:** This project is an academic machine learning research experiment. Its predictions are not clinical diagnoses or professional mental health assessments.

## 11. Project Resources

- [GitHub Repository](https://github.com/ponkojdas/Team18-ML-Survey)
- [Stress Detection Results](../results/stress/README.md)
- [Model Comparison Graph](../results/stress/stress_final_comparison.png)
- [Feature Importance Graph](../results/stress/stress_feature_importance.png)
