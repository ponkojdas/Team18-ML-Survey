# Stress Detection: Research Paper vs Our Experimental Results

## 1. Reference Research Paper

**Title:** Dreaddit: A Reddit Dataset for Stress Analysis in Social Media

**Authors:** Elsbeth Turcan and Kathleen McKeown

**Year:** 2019

**Dataset:** Dreaddit

## 2. Our Experimental Setup

We used the Dreaddit dataset and TF-IDF feature extraction to train three machine learning models:

- Logistic Regression
- Linear SVM
- K-Nearest Neighbors (KNN)

## 3. Our Experimental Results

| Model | Accuracy | Stress F1-score |
|---|---:|---:|
| Logistic Regression | 70.21% | ~73% |
| Linear SVM | 69.09% | ~71% |
| KNN | 60.70% | ~64% |

Our best baseline model was Logistic Regression.

## 4. Original Paper Results

| Model | F1-score |
|---|---:|
| N-gram baseline | 74.41% |
| Logistic Regression + Domain Word2Vec | 79.80% |
| Logistic Regression + Fine-tuned BERT | 79.37% |
| BERT-base | 80.65% |

## 5. Comparative Analysis

Our Logistic Regression model achieved an approximate stress-class F1-score of 73%, whereas the original paper reported 80.65% F1-score for BERT-base.

The original paper's Logistic Regression model with domain-specific Word2Vec features achieved 79.80% F1-score.

These results indicate that our current baseline models have room for improvement.

## 6. Conclusion and Future Work

Logistic Regression performed best among our three baseline models.

In future experiments, we plan to explore additional linguistic and stress-related features, semantic representations, and a DORIS-inspired approach with a Gradient Boosting classifier.

**Note:** This is a preliminary benchmark comparison, not an exact reproduction of the original paper's experimental setup.
