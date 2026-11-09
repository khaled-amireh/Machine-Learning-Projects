# Original figure provenance and reading guide

Every PNG under `docs/figures/` is a **verbatim base64-decoded copy of an existing `image/png` output** in [Simple_Linear_Regression_Project.ipynb](../Simple_Linear_Regression_Project.ipynb). The notebook is unchanged. No figure was rerendered, retouched, relabeled, generated from synthetic points, or recomputed. Filenames describing defects clarify the documentation without altering original titles.

## Provenance manifest

| Documentation asset | Physical source cell / ID | Pixels | PNG SHA-256 |
|---|---|---|---|
| [TV training](figures/tv-train.png) | 24 / `760721f0` | 563 × 454 | `70eb1de9201ea1b911a58353985aa091a5794d310c5f96f5d1d98c16a9e9aecc` |
| [TV test](figures/tv-test.png) | 26 / `e6c3ae82` | 576 × 454 | `6db3d8898316739214b2afdb26f0bedbc2b510a1d8c9c0642e1840733bd6e306` |
| [Radio training](figures/radio-train.png) | 39 / `0b7c2e91` | 563 × 454 | `987bb7afa96c47f02499817671218c88d1c95a3c9057e02e5dfce0a86db3f7a9` |
| [Radio nominal test](figures/radio-test-labeled.png) | 41 / `2682780b` | 563 × 454 | `28ad8425cc1792a5e71648f54e58836e8a940e6135bf0dedac3c959c21a2918e` |
| [Newspaper training](figures/newspaper-train.png) | 54 / `e21c251b` | 563 × 454 | `1ccb85d704bb48b8bf8294a654396ffde736930092df6cd5dd288c784d6caf92` |
| [Newspaper nominal test](figures/newspaper-test-labeled.png) | 56 / `971e0919` | 563 × 454 | `71aa369395e2e527ca5f71c7954fa04923e69113329604fe6f765382dde169c2` |
| [R² comparison](figures/comparison-r2.png) | 63 / `5a177fc8` | 548 × 393 | `18e102599308a7562440c5e90ddfedc5e31842df4efb67038118944c2cdb8ab1` |
| [MSE comparison](figures/comparison-mse.png) | 65 / `d4b08c63` | 532 × 393 | `5772acebe1f11b695655355e7ff1eeb9e405fbac115f9c6383e8181f43c35994` |
| [RMSE comparison](figures/comparison-rmse.png) | 67 / `14a5d642` | 523 × 393 | `b5fc0375abc489b3e1e24fae0be9b5628a73a030d01963840b4a65e90eb38f02` |

## Fitted-line plots

All channel plots place recorded channel expenditure on the horizontal axis and recorded Sales on the vertical axis. Red scatter points are observations. Blue lines evaluate the fitted model at `X_train`, including in the TV test plot. For a single affine regressor, connecting unsorted training coordinates still follows the same fitted line; sorting would improve rendering clarity but is not a demonstrated metric error.

| Channel | Training figure | Figure labeled “Testing Set” |
|---|---|---|
| TV | Training observations, training-fitted line | Test observations, training-fitted line evaluated on training coordinates |
| Radio | Training observations, training-fitted line | **Training observations repeated under a test title** |
| Newspaper | Training observations, training-fitted line | **Training observations repeated under a test title** |

The Radio and Newspaper nominal-test plots cannot support visual claims about holdout errors. Metric cells use `y_test` and predictions on `X_test`, independently of the arrays scattered in these plot cells. This confirmed visualization defect does not by itself invalidate the numerical scores.

Visually, TV has an upward training-fitted line and substantial remaining spread on its valid test scatter. Radio's upward training line has considerable scatter. Newspaper's line is comparatively shallow with broad training-target variation. These are qualitative readings of saved images, not newly computed correlations or formal assumption tests.

## Comparison bars

The three bar charts visualize the manual DataFrame in cell 61. Its constants agree with saved metric streams at inspection time. R² is dimensionless and may be negative; MSE squares the recorded sales scale; RMSE uses the recorded sales scale. Error magnitudes should not be compared to a different dataset or interpreted as currency without provenance.

There are no saved residual plots, predicted-versus-actual plots, uncertainty bands, partial dependence plots or feature-importance charts. No such evidence is implied by this gallery. All nine original images were visually inspected during documentation QA.
