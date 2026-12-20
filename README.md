# Machine Learning Coursework

**Applied machine learning projects by Catalina Mena**

This portfolio presents two end-to-end coursework projects completed for **Machine Learning with Python** in the Minor Amsterdam Data Science and Artificial Intelligence program. The work emphasizes reproducible analysis, responsible model evaluation, and clear interpretation of results.

## Projects

| Assignment | Problem | Models | Key result |
|---|---|---|---|
| [Student Performance](assignment-1/student-performance/) | Classify final pass/fail outcomes and predict final grades | k-NN, ordinary least squares, Ridge, Lasso | Lasso achieved the strongest test performance for baseline grade prediction |
| [Adult Income](assignment-2/adult-income/) | Predict whether an adult earns more than $50K | Logistic regression, feature-selection pipelines, decision tree, random forest | Random forest achieved approximately 86% cross-validation accuracy |

## Skills Demonstrated

- Data exploration and visualization
- Train/test splitting and cross-validation
- Missing-value analysis and preprocessing pipelines
- Feature scaling and categorical encoding
- k-NN, linear regression, regularization, decision trees, and random forests
- Model selection, feature importance, and leakage prevention
- Interpreting model limitations and practical impact

## Reviewing the Portfolio

1. Start with the project summaries in the table above.
2. Open the linked README for the model choice and measured results.
3. Review the notebooks for the complete exploratory analysis, code, visualizations, and interpretations.
4. Use the dependencies below to reproduce the analyses.

## Environment

The notebooks use Python and common scientific Python libraries. Install the project dependencies with:

```bash
python -m pip install -r requirements.txt
```

Open a notebook from Jupyter or VS Code:

```bash
jupyter notebook
```
