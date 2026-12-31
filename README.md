# Team18-ML-Survey
A Survey on Depression and Stress Detection using Machine Learning and NLP



## Stress Detection Experiments

### Dataset
Dreaddit - A Reddit Dataset for Stress Analysis.

### Machine Learning Models
- Logistic Regression
- Linear SVM
- K-Nearest Neighbors (KNN)

### Baseline Results

| Model | Accuracy | Stress F1-score |
|---|---:|---:|
| Logistic Regression | 70.21% | ~73% |
| Linear SVM | 69.09% | ~71% |
| KNN | 60.70% | ~64% |

**Best Baseline Model:** Logistic Regression

### Research Comparison
Our baseline results were compared with the original Dreaddit research paper.

The original paper reported an F1-score of 80.65% for BERT-base.

See the detailed comparison: [Stress Result Comparison](documentation/stress_result_comparison.md)

### Project Files
- [Stress Detection Notebook](notebooks/Team18_Stress_Detection_ipynb.ipynb)
- [Model Comparison CSV](results/stress/stress_model_comparison.csv)
- [Accuracy Graph](results/stress/stress_model_accuracy.png)

### Future Work
- Stress-related feature engineering
- DORIS-inspired methodology adaptation
- Gradient Boosting classification
- Further model evaluation
