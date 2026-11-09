# Regression methodology and interpretation

## Implemented estimator

TV, Radio and Newspaper each instantiate `LinearRegression()` (cells 20, 35, 50). With one numeric predictor and an intercept, ordinary least squares minimizes the training sum of squared residuals. The feature matrices have shape `(160, 1)` for fitting and `(40, 1)` for test prediction; corresponding targets have shapes `(160,)` and `(40,)`.

For a predictor `x`, `predicted_sales = intercept + coefficient * x`. The coefficient's dimension is recorded Sales scale per recorded channel-spend scale. There are no saved coefficient/intercept printouts and no hypothesis tests, standard errors or confidence intervals. Claims of statistical significance, marginal ROI or causal incremental sales would exceed the evidence.

The general [scikit-learn estimator reference](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html) explains the API; actual repository usage and historical environment are established by the source and saved outputs, not by today's defaults alone.

## Holdout and alignment

Cells 16, 31, 46 extract one feature from the same DataFrame without reordering it. Each independently obtains `Sales` from the final column. Cells 18, 33, 48 use identical `train_test_split` calls with `test_size=0.2, random_state=1`. Targets and predictors enter the same call, preserving pair alignment. The test observations do not enter `reg.fit`.

A separate **index-only** replay of the split, with no estimator creation, fitting or prediction, verified 160 training and 40 test positions with no overlap. The zero-based test data-row indices were:

```text
58, 40, 34, 102, 184, 198, 95, 4, 29, 168,
171, 18, 11, 89, 110, 118, 159, 35, 136, 59,
51, 16, 44, 94, 31, 162, 38, 28, 193, 27,
47, 165, 194, 177, 176, 97, 174, 73, 69, 172
```

This verifies the split's structure in the inspection environment. It does not recreate historical predictions or certify the original execution environment. Complete-record duplicates are absent, but repeated entities or time dependence cannot be checked without identifiers and collection metadata.

## Assumptions and diagnostic boundaries

- **Mean form:** a straight line may omit curvature, interactions and saturation. No model-form test is saved.
- **Independence and sampling:** the collection design is unknown. A random row split need not represent future markets or periods.
- **Variance and uncertainty:** the original plots suggest differing scatter across spend levels, but no formal heteroscedasticity test or interval calculation is implemented. This is a visual question, not a confirmed statistical defect.
- **Influence:** squared errors can emphasize influential records. No leverage/Cook's-distance calculation or removal is present; visible extreme observations are not automatically invalid.
- **Generalization:** only one holdout is evaluated. The small difference between TV and Radio is not accompanied by uncertainty or a significance analysis.
- **Causality:** independent single-feature fits do not adjust for co-spend, prices, promotions or market size. Observational prediction does not identify the effect of reallocating budget.

Normal errors are not required merely to compute least-squares point predictions. Residual distribution and variance assumptions become especially relevant to conventional inferential claims, which this notebook does not make numerically.

## What was not implemented

There is no advertising feature-combination model, scikit-learn Pipeline, scaling, imputation, category encoding, polynomial expansion, cross-validation, hyperparameter tuning, Ridge/Lasso estimator, residual diagnostic suite, or uncertainty interval. These can be considered later; their absence alone is not a coding bug. The housing notebook is a distinct experiment with different data and preprocessing.
