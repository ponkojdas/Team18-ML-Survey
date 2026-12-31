# Stress Detection Results

## Dataset
Dreaddit Dataset (Reddit-based stress detection dataset).

## Models Implemented
1. Logistic Regression (TF-IDF)
2. Linear SVC (TF-IDF)
3. K-Nearest Neighbors (TF-IDF)
4. Gradient Boosting (Numerical Linguistic and Social Features)

## Model Performance Comparison

| Model | Accuracy | Stress Precision | Stress Recall | Stress F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.21% | 69.02% | 76.69% | 72.66% |
| Linear SVC | 69.09% | 68.59% | 73.98% | 71.19% |
| KNN | 60.70% | 60.73% | 67.48% | 63.93% |
| Gradient Boosting | 74.27% | 72.51% | 80.76% | 76.41% |

## Best Performing Model

Gradient Boosting

- Accuracy: 74.27%
- Stress Precision: 72.51%
- Stress Recall: 80.76%
- Stress F1-score: 76.41%

## Visualizations

### Model Performance Comparison
![Model Comparison](stress_final_comparison.png)

### Feature Importance
![Feature Importance](stress_feature_importance.png)

## Feature Importance Analysis

Top important features identified by Gradient Boosting:

1. lex_liwc_Tone
2. lex_liwc_i
3. lex_liwc_negemo
4. lex_liwc_Clout
5. lex_liwc_focuspresent

## Result Files

- [Final Model Comparison CSV](stress_final_model_comparison.csv)
- [Feature Importance CSV](stress_feature_importance.csv)
- [Model Comparison Graph](stress_final_comparison.png)
- [Feature Importance Graph](stress_feature_importance.png)

## Note

The TF-IDF models use textual features, whereas Gradient Boosting uses numerical linguistic and social features. Therefore, their results are not a strictly controlled comparison of algorithms using identical feature representations.
