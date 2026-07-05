# Dry Bean Classification Benchmark

A notebook-based supervised-learning study on the UCI Dry Bean dataset. It compares linear and nonlinear support-vector classifiers for predicting seven bean varieties from geometric shape measurements.

## Dataset and task

The included CSV contains 13,611 observations with 16 numerical morphology features and a categorical class label. The notebook performs data inspection, class-distribution analysis, feature scaling, model training, metric comparison, and decision-boundary visualization.

## Models

- Linear SVC
- RBF-kernel SVC
- Polynomial-kernel SVC
- Nystroem kernel approximation with a linear SVC stage

Saved notebook results report the RBF SVC as the strongest tested baseline at approximately 92.5% accuracy. Re-run the notebook in your environment before citing results.

## Run

```bash
python -m venv .venv
pip install -r requirements.txt
jupyter lab dry_bean_classification_analysis.ipynb
```

## Reproducibility notes

The repository includes the dataset for convenience. A stronger follow-up should use stratified cross-validation, hyperparameter search performed only on training folds, per-class confusion matrices, and a final untouched test split. Dataset provenance and license should be verified before redistribution or publication.
