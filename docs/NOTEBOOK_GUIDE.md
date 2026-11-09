# Notebook reading guide

Open the original notebooks for their saved outputs. **Cell numbers below count every physical cell, including markdown**, starting at one. Execution labels such as `In [128]` are different. This guide describes source and saved evidence; it does not certify a new clean-kernel execution.

## Advertising notebook: 67 cells

File: [Simple_Linear_Regression_Project.ipynb](../Simple_Linear_Regression_Project.ipynb).

| Cells | Purpose | Saved evidence / constraint |
|---|---|---|
| 2, 4 | Imports; read `Advertising.csv` | pandas, NumPy, Matplotlib, scikit-learn; relative root-level CSV path |
| 7 | `dataset.info()` | 200 rows, four non-null `float64` columns |
| 9 | `dataset.describe()` | Counts, mean, sample standard deviation, quartiles, ranges |
| 11 | `dataset.isnull().sum()` | Zero per column; no imputation |
| 13 | `dataset.duplicated().sum()` | Zero duplicate complete records; no deletion |
| 16, 18, 20, 22 | TV select / split / fit / predict | Feature column 0, final-column target, default estimator |
| 24, 26, 28 | TV train plot / test plot / metrics | Test scatter uses test data; line uses training coordinates |
| 31, 33, 35, 37 | Radio select / split / fit / predict | Feature column 1; otherwise same settings |
| 39, 41, 43 | Radio train plot / nominal test plot / metrics | Cell 41 incorrectly scatters training rows |
| 46, 48, 50, 52 | Newspaper select / split / fit / predict | Feature column 2; otherwise same settings |
| 54, 56, 58 | Newspaper train plot / nominal test plot / metrics | Cell 56 incorrectly scatters training rows |
| 61 | Comparison DataFrame | Hand-entered constants, not live aggregation of per-model objects |
| 63, 65, 67 | R² / MSE / RMSE comparison bar charts | Derived from the comparison DataFrame |

The single-channel blocks reuse `X`, `y`, `reg`, `X_train`, `X_test`, `y_train`, `y_test`, `y_pred`, `mse`, `rmse`, and `r2`. Reading a prior plot cell after a later model has run can therefore display a different model under an old title. This is a state-management risk for future interactive use, not proof that the current saved metric streams are incorrect.

## What exploration actually establishes

The descriptive checks establish the visible numeric schema, range and absence of missing/duplicate complete records. The fitted-line charts display raw channel values and sales with a model overlay. They do not quantify uncertainty, identify causal effects, or establish all regression assumptions. No residual distribution, Q–Q plot, influence diagnostic, correlation coefficient or validation-curve analysis is implemented.

## Housing notebook: 26 cells

File: [Multiple_Linear_Regression_Project.ipynb](../Multiple_Linear_Regression_Project.ipynb).

| Cells | Purpose | Evidence boundary |
|---|---|---|
| 2, 4 | Imports; read `AmesHousing.csv` | Dataset absent from checkout |
| 6–9 | Info / describe / missingness / duplicates | Saved output: 2,930 rows, 82 columns, original missing values, zero duplicate complete rows |
| 11–12 | Fill missing values; check remaining nulls | Full-data mode and median used before splitting |
| 14 | All columns except `SalePrice` into X; `SalePrice` into y | Includes `Order` and `PID`; not an advertising experiment |
| 16 | One-hot encode categorical columns | `ct.fit_transform(X)` occurs before the holdout split |
| 18, 20, 22–23 | Split / fit / predict / print pairs | 80/20, seed 1; pair display rounded to three decimal places |
| 25–26 | Metrics and conclusion | Housing R² 0.7409794051822707; MAE 29405.01871295965; MSE 1606427201.9452837; RMSE 40080.259504465335 |

There are no saved PNG plots in the housing notebook. Its large printed encoded matrix is a saved output and remains untouched. The missing dataset and pre-split preprocessing restrict reproducibility and evaluation confidence independently of the advertising study.
