# Diabetes Risk Prediction

A binary classification experiment using 768 observations, eight clinical predictors and a diabetes outcome. The original exploratory report is retained alongside a separate executable logistic regression benchmark.

**Contents:** [Benchmark](#benchmark) · [Run](#run)

## Benchmark

[benchmark.py](benchmark.py) treats zero values in glucose, blood pressure, skin thickness, insulin and BMI as missing measurements. A stratified 75/25 split separates training and test observations. Median imputation and standardisation are fitted only on the training data, followed by logistic regression.

Evaluation reports ROC-AUC, balanced accuracy and Brier score on the held-out observations.

## Run

Python 3.11:

```bash
python -m pip install -c constraints-ci.txt numpy pandas scikit-learn
python benchmark.py
python -m unittest discover -s tests -v
```

| File | Contents |
| --- | --- |
| [diabetes.csv](diabetes.csv) | Input dataset |
| [benchmark.py](benchmark.py) | Preprocessing, training and evaluation |
| [diabetes_project.html](diabetes_project.html) | Historical analysis report |
| [tests/](tests/) | Preprocessing, execution and repeatability tests |

The benchmark is separate from the historical report; it does not reproduce the original model. This is an educational analysis, not a clinically validated diagnostic tool.
