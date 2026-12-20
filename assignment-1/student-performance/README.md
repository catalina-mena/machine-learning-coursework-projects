# Student Performance

**Goal:** Explore the UCI Student Performance dataset, classify whether a Portuguese student passes the course, and predict the final grade.

**Dataset:** Portuguese secondary-school student records, 649 students and 33 source features.

## Methods

- Exploratory data analysis and visualization
- k-nearest neighbors with cross-validated selection of `k`
- Feature scaling and unit interpretation
- Ordinary least squares
- Ridge and Lasso regularization
- Residual analysis
- Period-grade comparison

## Results

- The k-NN model reached approximately 83.44% test accuracy after cross-validation selected `k = 6`.
- Baseline OLS explained approximately 22.5% of test-set grade variance.
- Lasso provided the strongest baseline prediction among the grade models, with test $R^2$ around 0.262 and lower test MAE than competing baseline models.
- Including G1 and G2 increased test $R^2$ to approximately 0.84–0.86 and reduced test MAE to around 0.8 grade points.

## Notebook

Open [`student-performance.ipynb`](student-performance.ipynb).
