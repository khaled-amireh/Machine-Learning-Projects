# Saved metric evidence

## Authoritative advertising values

All numbers below are copied from saved stdout in [the advertising notebook](../Simple_Linear_Regression_Project.ipynb), not newly fitted models.

| Channel | Cell / ID / execution count | MSE | RMSE | R² |
|---|---|---:|---:|---:|
| TV | 28 / `d20751ec` / 128 | 10.85934532560827 | 3.2953520791575928 | 0.41535307148347855 |
| Radio | 43 / `16a7e974` / 135 | 11.940633086605168 | 3.455522114906106 | 0.35713855215895074 |
| Newspaper | 58 / `019add50` / 142 | 21.855358682807495 | 4.674971516791038 | -0.17665180933129299 |

Each metric cell uses the matching block's `y_test` and `y_pred`. Predictions originate from `reg.predict(X_test)` in cells 22, 37 and 52 after a training-only fit. No advertising MAE is imported or computed.

## Arithmetic consistency checks without training

1. Parsed each saved stdout stream and the literal comparison DataFrame in cell 61: all nine constants match exactly as Python numeric values.
2. Checked `RMSE ** 2` against MSE for all channels within floating-point precision.
3. Used only the CSV targets and the documented index-only split to check R²'s denominator. The 40 test targets have mean approximately `14.8675`, total centered sum of squares `742.96775`, and mean centered square `18.57419375`.
4. Checked each saved score against `1 - (40 * saved_MSE / 742.96775)`; all agree within floating-point precision.

The denominator and target mean are audit consistency quantities, not new model performance results. No advertising per-row predictions or fitted coefficients are stored as numeric outputs, so reconstructing every residual and independently validating MSE against predictions would require an authorized fresh experiment. Matching arithmetic does not establish that every historical cell was executed from a clean kernel.

## Metric interpretation

MSE is the mean squared residual on the test target; RMSE is its square root. RMSE expresses error in the recorded sales scale, while MSE squares that scale. A value such as TV's RMSE `3.2953520791575928` must not be translated into currency, revenue or a number of products without verified units.

R² compares residual squared error with the test target's centered squared variation. The [official R² reference](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html) documents its range and constant-target edge cases. Here the target varies, and Newspaper's negative R² means its residual squared error exceeds that reference variation. It does not mean “negative classification accuracy.”

## Comparison boundaries

Identical row order and identical calls to [`train_test_split`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html) support a shared holdout across all three models. One channel's coefficient cannot be treated as an adjusted effect of that channel holding other channels constant: the other channels are omitted. No uncertainty calculation supports a universal channel ranking or causal allocation policy.

Cell 61's manual constants are currently accurate, but comparison bars depend on those constants rather than retained model results. Radio/Newspaper plot-label errors are independent of numerical scoring: they do not change which arrays enter the metric functions.

## Housing values are outside this comparison

The companion notebook's cell 25 saves R² `0.7409794051822707`, MAE `29405.01871295965`, MSE `1606427201.9452837`, and RMSE `40080.259504465335` for `SalePrice`. These values cannot be compared numerically to advertising errors, and its R² cannot rank advertising models. Its held-out evaluation has a separate preprocessing concern; see the audit.
