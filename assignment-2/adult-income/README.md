# Adult Income

**Goal:** Predict whether an adult earns more than $50,000 per year using demographic and employment data.

**Dataset:** 10,000 records sampled from the UCI Adult dataset.

## Methods

- Data quality and missing-value analysis
- Numeric and categorical preprocessing pipelines
- Logistic regression
- Univariate feature selection
- L1-based model feature selection
- Leakage-safe cross-validation
- Decision tree and random forest modeling
- Feature-importance analysis

## Results

- Missing-value handling and categorical encoding were evaluated inside cross-validation pipelines.
- Grid search selected approximately 30–40 of the one-hot encoded features for univariate selection.
- A decision tree with depth 6 achieved approximately 85.3% cross-validation accuracy.
- Random forest achieved approximately 86% cross-validation accuracy and was selected as the final model.
- Test accuracy closely matched cross-validation accuracy, supporting the leak-free evaluation setup.

## Notebook

Open [`adult-income.ipynb`](adult-income.ipynb).
