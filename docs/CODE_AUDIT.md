# Read-only regression code audit

Audit date: 2026-11-09 (Asia/Amman). Baseline: `3b26f38f7460b81dbbc6c5c198349988e8fc0912`.

## Executive verdict

**The three advertising models are present, use aligned single-feature inputs and comparable held-out rows, and calculate the documented regression metrics correctly in source.** Saved scores and comparison constants agree. TV leads on this saved holdout; that ranking is neither causal evidence nor a universal channel-performance conclusion.

The confirmed advertising defect is visual: Radio and Newspaper plots labeled “Testing Set” use training observations. No confirmed numerical scoring error was found for advertising. The separate housing notebook has confirmed pre-split learning of preprocessing information and a missing raw input file. Neither its results nor its higher R² belong in the advertising comparison.

This is a static source, saved-output and read-only data audit. **No notebook cells, estimator fitting, model prediction, or plot generation were executed.** An index-only split check and arithmetic checks on existing metric outputs were performed. This does not certify a clean-kernel historical execution or independently recompute advertising predictions.

## Scope, references and classifications

- All four originally tracked files were inspected; the full analytical files were hashed before edits. See [repository evidence](REPOSITORY_EVIDENCE.md).
- `SLR` below means [Simple_Linear_Regression_Project.ipynb](../Simple_Linear_Regression_Project.ipynb); `MLR` means [Multiple_Linear_Regression_Project.ipynb](../Multiple_Linear_Regression_Project.ipynb).
- Cells are **one-based physical positions**, including markdown; IDs identify the exact cells. A source line number is local to that cell, not a JSON file line.
- **Confirmed** means the issue is demonstrated by source or tracked-file inventory. **Potential** means a concrete risk exists but a resulting incorrect saved value has not been demonstrated. **Unverified** is used for claims that cannot be checked; these are listed as boundaries rather than invented defects.
- Severity describes potential practical impact. It does not quantify score inflation or assert an unmeasured effect.

| Finding | Severity | Status | Scope |
|---|---|---|---|
| AUD-01: mislabeled test scatters | Medium | Confirmed | Advertising visualization |
| AUD-02: manual comparison constants | Medium | Potential | Advertising comparison maintenance |
| AUD-03: preprocessing learned before split | High | Confirmed | Housing evaluation |
| AUD-04: housing input missing | Medium | Confirmed | Housing reproducibility |
| AUD-05: reused mutable notebook state | Low | Potential | Advertising interactive execution |

**Counts: 0 Critical, 1 High, 3 Medium, 1 Low.** Three findings are Confirmed and two are Potential. These counts include reproducibility and presentation defects; they are not five proven numerical errors.

## AUD-01 — Test-labeled plots show training observations

- **Severity:** Medium. **Status:** Confirmed.
- **Exact source:** SLR cell 41, ID `2682780b`, source line 1; SLR cell 56, ID `971e0919`, source line 1. Their source line 3 sets a “Testing Set” title.
- **Supporting evidence:** both cells call `plt.scatter(X_train,y_train,color='red')`. The saved Radio and Newspaper nominal-test figures repeat the respective training scatters. Their metric cells 43 and 58 instead use `y_test,y_pred`.
- **Technical explanation:** visualizing training observations under a holdout title misrepresents which rows the reader sees. The training-fitted regression line itself is expected; the wrong scatter arrays are the defect.
- **Potential effect on results:** invalid visual evidence of holdout fit and possible overconfidence from reading these figures. No numerical MSE/RMSE/R² change follows from this plot code, which does not overwrite test predictions.
- **Minimal recommended correction:** in a separately authorized code change, scatter `X_test,y_test` in those two cells and retain a clearly labeled training-fitted line. Do not alter targets, splits or saved metrics merely to repair labels.
- **Fresh experiment necessary:** no new fit is mathematically necessary if the original matching fitted state can be recovered. Regenerating correct saved plots requires controlled execution; a clean run would be preferable if that state is unavailable. **No correction was applied here.**

## AUD-02 — Comparison values are manually transcribed

- **Severity:** Medium. **Status:** Potential.
- **Exact source:** SLR cell 61, ID `a426d22b`, source lines 1–6; consumers in cells 63, 65 and 67.
- **Supporting evidence:** `pd.DataFrame` is built from literal MSE, RMSE and R² lists rather than stored per-model evaluation results. The nine constants currently match saved stdout from cells 28, 43 and 58 exactly.
- **Technical explanation:** changing or rerunning a model will not automatically update these constants. The comparison can silently retain old results even when individual outputs change.
- **Potential effect on results:** future stale tables or bars could show an obsolete ranking or score. **No current mismatch was found.**
- **Minimal recommended correction:** retain each model's evaluated metrics when computed and construct the comparison from those retained records instead of hand-entered constants.
- **Fresh experiment necessary:** not to establish this risk or validate the current literal-to-output agreement. After a later implementation change, a controlled run is needed to confirm that the comparison updates from the new results.

## AUD-03 — Housing preprocessing learns from the full dataset

- **Severity:** High. **Status:** Confirmed.
- **Exact source:** MLR cell 11, ID `c624ea10`, expressions `dataset["Electrical"].mode()[0]` and `dataset["Lot Frontage"].median()`; cell 16, ID `9b07bb7b`, source line 3 `X = ct.fit_transform(X)`; split only occurs in cell 18, ID `12713e90`.
- **Supporting evidence:** full-data mode/median fills and one-hot encoder fitting precede `train_test_split(X,y,test_size=0.2,random_state=1)` in the source and saved execution ordering. The saved original missing-value counts include one Electrical value and 490 Lot Frontage values. Deterministic “No Garage”/zero fills are distinct from these learned statistics.
- **Technical explanation:** the holdout contributes feature-distribution information to imputation and category discovery before the training-only estimator fit. This is preprocessing information leakage, **not demonstrated direct target leakage**. The encoder's category vocabulary and imputation statistics should be learned from training rows alone. See scikit-learn's [data-leakage guidance](https://scikit-learn.org/stable/common_pitfalls.html).
- **Potential effect on results:** housing scores no longer represent a completely untouched raw-data holdout. The size and direction of the score change are unmeasured; it would be incorrect to claim a particular inflation or that this explains the reported R². Advertising does not perform these operations.
- **Minimal recommended correction:** split raw predictors and target first; learn data-dependent imputers and the encoder using training rows, then transform the test rows with those fitted objects. Preserve deterministic semantic fills as appropriate. A training-fitted preprocessing pipeline would help enforce this boundary, including a deliberate policy for unseen categories.
- **Fresh experiment necessary:** **yes**, to evaluate housing performance under corrected preprocessing after recovering the exact dataset. Existing saved metrics should not be silently relabeled as corrected.

## AUD-04 — Housing raw input is absent

- **Severity:** Medium. **Status:** Confirmed.
- **Exact source:** MLR cell 4, ID `d5601540`, source line 1: `dataset=pd.read_csv("AmesHousing.csv")`; starting tracked-file inventory in the evidence ledger.
- **Supporting evidence:** `AmesHousing.csv` is not one of the four tracked files and was not present in the inspected root. The only tracked CSV is `Advertising.csv`. Saved MLR summaries describe a different, 2,930-row, 82-column housing table.
- **Technical explanation:** a fresh checkout cannot satisfy the relative input path or reproduce the housing workflow. Saved summaries do not establish the bytes, provenance, permissions or complete integrity of the missing dataset.
- **Potential effect on results:** no change to existing saved numbers, but independent verification of the housing target, missingness, duplicate/entity structure and learned preprocessing is blocked. The advertising notebook has its required CSV and is unaffected by this missing file.
- **Minimal recommended correction:** recover the exact original input, record its source, usage rights and checksum, and document its placement or an appropriate retrieval procedure. Do not substitute the advertising file or assume any similarly named download is identical.
- **Fresh experiment necessary:** not just to recover and inventory the input; **yes** to verify housing results through a controlled execution, particularly after AUD-03 is corrected.

## AUD-05 — Shared mutable variables permit out-of-order mislabeling

- **Severity:** Low. **Status:** Potential.
- **Exact source:** SLR feature/model/prediction assignments in cells 16/20/22, 31/35/37 and 46/50/52; metric assignments in cells 28, 43, 58. Plot cells 24, 26, 39, 41, 54 and 56 refer to these shared names while hard-coding channel titles.
- **Supporting evidence:** each model overwrites `X`, `y`, `reg`, split arrays, `y_pred`, `mse`, `rmse` and `r2`. Reexecuting a TV plot after the Newspaper block could therefore use Newspaper state under the TV title.
- **Technical explanation:** notebook cells depend on current kernel state, not solely their physical location. Increasing saved execution counts support a sequential saved narrative but do not prove an isolated clean-kernel session.
- **Potential effect on results:** future interactive use could mix labels, arrays or model objects, or score a prediction from a different state. No such saved numerical mismatch is demonstrated in this audit.
- **Minimal recommended correction:** retain distinct per-channel model/results records or isolate each experiment's state; restart and execute in order when verifying a new run.
- **Fresh experiment necessary:** no to demonstrate the state dependency; yes for confidence in new outputs after a later restructuring. No variable or notebook cell was changed in this task.

## Coverage A — Dataset integrity

| Check | Advertising evidence | Housing evidence / boundary |
|---|---|---|
| Shape and types | CSV parse and cell 7 agree: 200 × 4, numeric; saved types all `float64` | Saved cell 6: 2,930 × 82 with mixed types; raw file absent |
| Missingness and target | No blanks/nulls in CSV or saved cell 11, including Sales | Saved cell 8 contains predictor missingness; SalePrice count 2,930 in cell 7; raw confirmation unavailable |
| Duplicates | Zero complete duplicate records, independently checked and saved in cell 13 | Saved cell 9 reports zero complete duplicates; cannot independently check |
| Invalid expenditure | All channel values numeric, finite and nonnegative; Radio zero is allowed by current code | Not an advertising dataset; no housing price/expenditure validation claim |
| Cross-split observations | Index-only split has disjoint row positions; no complete duplicates exist in advertising CSV | Raw entity/PID duplication across splits unverified |
| Provenance and real units | Undocumented; no original publisher or scaling assumed | Dataset name and saved summary do not identify original bytes or usage rights |

Repeated single-feature values are not duplicate complete observations. Unknown campaign/market/time identity limits leakage checks even when row indices do not overlap. No untested claim that repeated entities actually cross the split is made.

## Coverage B — Splitting and preprocessing

SLR cells 18, 33, 48 use the same 80/20 split and seed 1 on identically ordered rows and targets. The index-only check confirms 160 training and 40 test positions with no overlap. `reg.fit` receives only training arrays. All features are selected positionally, without automated target-driven selection; there is no learned preprocessing for advertising. Full-data summaries are visible before splitting, so a broader human decision process cannot be reconstructed. No test-guided tuning loop or automated leakage mechanism was found in source.

Housing also uses an 80/20 split and seed 1, but learned preprocessing precedes it (AUD-03). Raw-data ordering, grouping and entity independence cannot be independently verified without its input. The three advertising experiments are comparable to one another; the housing experiment is not part of that comparison.

## Coverage C — Regression correctness

Advertising selections in cells 16, 31, 46 produce `(200, 1)` X arrays; targets have shape `(200,)`. Each paired split preserves X/y alignment. Default `LinearRegression()` is fitted to `(160, 1)` training X and `(160,)` training y in cells 20, 35, 50. Test prediction uses the corresponding `(40, 1)` X in cells 22, 37, 52. No target column is included in advertising X. Numeric finite values and one predictor satisfy the relevant input-shape contract.

Positional selection is sensitive to future CSV column reordering, but the current header and selected features are correct. Coefficients/intercepts are not saved numerically. Their interpretation is predictive Sales-scale change per channel-scale unit and predicted response at zero, respectively, not causal return or an empirically measured no-spend baseline.

Housing drops `SalePrice` from X in cell 14 and uses it as y; source does not directly include the target in predictors. All remaining columns, including `Order` and `PID`, are retained. Whether identifiers act as proxies, amplify group dependence or harm generalization is unverified without raw-data investigation. Keeping them is not classified as a confirmed leakage bug here.

## Coverage D — Metric and plot consistency

- SLR cells 28, 43, 58 correctly call `mean_squared_error(y_test,y_pred)`, take `np.sqrt(mse)`, and call `r2_score(y_test,y_pred)`. No advertising MAE exists.
- Exact [saved values](METRICS.md) agree with the manual comparison. RMSE squared agrees with MSE, and the saved R² values agree with the shared test-target variation and saved MSE within floating-point precision.
- Advertising per-row prediction arrays are not saved numerically; an independent residual-by-residual MSE check would require a new experiment. Chart inspection cannot replace that check.
- Radio/Newspaper chart labels disagree with scattered arrays (AUD-01). TV's test scatter uses test rows. Training coordinates for a fitted line are not themselves metric leakage.
- MLR cell 25 correctly passes `y_test,y_pred` to R², MAE and MSE and takes square-root MSE for RMSE. Its saved rounded prediction/target printout is not an exact-precision prediction artifact, and its preprocessing boundary remains problematic.
- RMSE/MAE use the target scale, MSE its square, and R² is dimensionless. Advertising scaling is undocumented; housing metric units are not asserted from a filename alone. R² is not classification accuracy.

## Coverage E — Statistical interpretation and unverified boundaries

There is no randomized intervention or adjustment design supporting causal channel-effect claims. The old README's “drives sales” framing was unsupported and is corrected in documentation. The raw notebook results establish predictive performance on one holdout, not a budget policy or financial uplift.

Linearity, error variance, influence, independence and future-population stability are untested. Visual scatter invites later diagnostics but proves no formal assumption violation. No training-score comparison, learning curve, cross-validation or external test supports a confirmed overfitting/underfitting diagnosis. Missing these analyses is a methodological limitation, **not classified as a coding defect**. Confidence intervals, polynomial terms, interactions and regularization are future research options, not implemented improvements.

## Prioritized future corrections and reproducibility limits

1. Recover and identify the exact housing input, then correct training/test preprocessing boundaries before interpreting a fresh housing evaluation (AUD-04, AUD-03). This can materially change numerical results, with unknown magnitude/direction.
2. Correct the Radio and Newspaper test scatter arrays in a separately authorized change (AUD-01). This repairs visual validity; it does not by itself require changing numerical advertising scores.
3. Derive comparisons from retained metrics and isolate model state before new interactive experiments (AUD-02, AUD-05). Current comparison constants are accurate.
4. Record a reproducible environment and dataset provenance. No requirements/lockfile or dependency versions are tracked; notebook metadata records Python 3.11.9 only.
5. Evaluate repeated splits/cross-validation, residual and influence diagnostics, grouped/temporal structure if available, and a genuine multifeature advertising baseline. These require new experimental work and are not bug fixes already performed.

**Confirmed correctness problems:** misleading advertising test scatters; pre-split housing preprocessing. **Potential evaluation risks:** stale manual comparisons, mutable notebook state, unknown sampling/group independence and holdout uncertainty. **Reproducibility limits:** missing housing CSV, unrecorded dependency versions, absent advertising prediction artifacts and unverified original data provenance.

**Original-code protection:** this task made no corrections to code, notebook cells, metadata, outputs, data, model settings or existing charts. The [validation record](VALIDATION.md) provides final SHA-256 verification against the baseline. All recommended corrections remain future, separately authorized work.
