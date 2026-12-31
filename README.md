## Stress Detection

### Dataset
Dreaddit – A Reddit Dataset for Stress Analysis.

### Models Implemented
1. Logistic Regression (TF-IDF)
2. Linear SVC (TF-IDF)
3. K-Nearest Neighbors (TF-IDF)
4. Gradient Boosting (Numerical Linguistic and Social Features)

### Model Performance

| Model | Accuracy | Stress Precision | Stress Recall | Stress F1 |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.21% | 69.02% | 76.69% | 72.66% |
| Linear SVC | 69.09% | 68.59% | 73.98% | 71.19% |
| KNN | 60.70% | 60.73% | 67.48% | 63.93% |
| Gradient Boosting | 74.27% | 72.51% | 80.76% | 76.41% |

**Best Model:** Gradient Boosting

### Visual Results

![Model Comparison](results/stress/stress_final_comparison.png)

![Feature Importance](results/stress/stress_feature_importance.png)

### Important Features

- lex_liwc_Tone
- lex_liwc_i
- lex_liwc_negemo
- lex_liwc_Clout
- lex_liwc_focuspresent

### Research Comparison

The original Dreaddit study reported an F1-score of 80.65% for BERT-base. Our Gradient Boosting model achieved a Stress F1-score of 76.41%.

This is a preliminary comparison because the experimental setups and feature representations are different.

### Project Results

See [Stress Detection Results](results/stress/README.md) for detailed results, graphs and CSV files.

### Disclaimer

This is an academic machine learning research project. Its predictions are not clinical diagnoses.
