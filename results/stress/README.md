# Stress Detection Results

## 1. Dataset

**Dataset:** Dreaddit Dataset

Dreaddit is a Reddit-based dataset used for stress detection from social media text.

- Training samples: 2,838
- Testing samples: 715
- Text column: `text`
- Target column: `label`
- Class 0: Non-Stress
- Class 1: Stress

## 2. Models Implemented

We implemented and evaluated five machine learning and deep learning approaches:

1. Logistic Regression (TF-IDF)
2. Linear SVC (TF-IDF)
3. K-Nearest Neighbors (TF-IDF)
4. Gradient Boosting (Numerical Linguistic and Social Features)
5. StressRoBERTa (Transformer-based model)

## 3. Model Performance Comparison

| Model | Accuracy | Stress Precision | Stress Recall | Stress F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.21% | 69.02% | 76.69% | 72.66% |
| Linear SVC | 69.09% | 68.59% | 73.98% | 71.19% |
| KNN | 60.70% | 60.73% | 67.48% | 63.93% |
| Gradient Boosting | 74.27% | 72.51% | 80.76% | 76.41% |
| **StressRoBERTa** | **82.10%** | **79.04%** | **88.89%** | **83.67%** |

## 4. StressRoBERTa Implementation

We conducted a checkpoint-based reproduction attempt of the paper:

**StressRoBERTa: Cross-Condition Transfer Learning from Depression, Anxiety, and PTSD to Stress Detection**

- Base architecture: RoBERTa-base
- Pretrained checkpoint: `Amalq/stress-roberta-base`
- Framework: Hugging Face Transformers and PyTorch
- Maximum sequence length: 512
- Learning rate: 2e-5
- Training batch size: 16
- Evaluation batch size: 16
- Maximum epochs: 6
- Weight decay: 0.01
- Early stopping patience: 3
- Validation split: 10% of the original training set
- Random seed: 42
- Hardware: NVIDIA Tesla T4 GPU

The pretrained checkpoint was loaded with a newly initialized sequence-classification head and fine-tuned for binary stress classification.

### Dataset Split

| Subset | Samples |
|---|---:|
| Training | 2,554 |
| Validation | 284 |
| Testing | 715 |

### StressRoBERTa Test Performance

| Metric | Result |
|---|---:|
| Accuracy | 82.10% |
| Stress Precision | 79.04% |
| Stress Recall | 88.89% |
| Stress F1-score | 83.67% |
| Test Loss | 0.4642 |

### Classification Report

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Non-Stress | 0.86 | 0.75 | 0.80 |
| Stress | 0.79 | 0.89 | 0.84 |

### Confusion Matrix

![StressRoBERTa Confusion Matrix](stress_roberta_confusion_matrix.png)

Confusion Matrix:

| | Predicted Non-Stress | Predicted Stress |
|---|---:|---:|
| Actual Non-Stress | 259 | 87 |
| Actual Stress | 41 | 328 |

## 5. Comparison with the Research Paper

The referenced paper reports approximately 81% F1-score on Dreaddit.

Our implementation achieved a Stress F1-score of 83.67%.

This is a checkpoint-based reproduction attempt, not an exact reproduction. We used our own stratified validation split and the publicly available pretrained checkpoint. Differences in experimental setup may affect the results.

## 6. Feature Importance Analysis

The Gradient Boosting model identified the following important features:

1. `lex_liwc_Tone`
2. `lex_liwc_i`
3. `lex_liwc_negemo`
4. `lex_liwc_Clout`
5. `lex_liwc_focuspresent`

## 7. Result Files

### Traditional ML Results

- `stress_final_model_comparison.csv`
- `stress_feature_importance.csv`
- `stress_final_comparison.png`
- `stress_feature_importance.png`
- `stress_model_accuracy.png`
- `stress_model_comparison.csv`

### StressRoBERTa Results

- `stress_roberta_metrics.csv`
- `stress_roberta_predictions.csv`
- `stress_roberta_confusion_matrix.png`
- `training_history.json`

## 8. Important Notes

- TF-IDF models use textual features, whereas Gradient Boosting uses numerical linguistic and social features. Therefore, their results are not a strictly controlled comparison of algorithms using identical feature representations.
- StressRoBERTa uses a pretrained Transformer checkpoint and was fine-tuned on the Dreaddit training data.
- The fine-tuned model weights are stored separately because of their large file size.
- These models are experimental academic text-classification systems and are not intended for clinical diagnosis.

## 9. Conclusion

Among the evaluated approaches, StressRoBERTa achieved the highest Stress F1-score of 83.67%, followed by Gradient Boosting at 76.41%.

The results suggest that contextual Transformer-based representations can improve stress classification performance on the Dreaddit dataset compared with the traditional approaches evaluated in this project.
