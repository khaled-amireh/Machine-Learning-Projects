# Dataset evidence and dictionary

## Source and provenance

The advertising notebook reads `Advertising.csv` from its current working directory (physical cell 4, ID `eb5f540c`). The tracked CSV is sufficient to inspect the advertising experiment. No download is required after cloning.

There is no source URL, publisher attribution, collection date, geographic key, record ID, unit definition, or dataset license in the original tracked files. We therefore do not attribute this particular copy to an upstream publisher or assert currency/thousands-based scales. Its SHA-256 is recorded in the [baseline ledger](REPOSITORY_EVIDENCE.md).

## Schema and selection contract

| Zero-based column | CSV name | Meaning used by this project | Experiment selection |
|---:|---|---|---|
| 0 | `TV` | Recorded TV advertising expenditure | `dataset.iloc[:,[0]].values` (cell 16) |
| 1 | `Radio` | Recorded radio advertising expenditure | `dataset.iloc[:,[1]].values` (cell 31) |
| 2 | `Newspaper` | Recorded newspaper advertising expenditure | `dataset.iloc[:,[2]].values` (cell 46) |
| 3 | `Sales` | Recorded continuous sales response | `dataset.iloc[:,-1].values` (all three) |

The nested column index produces a two-dimensional `(200, 1)` feature matrix; the scalar final-column index produces a `(200,)` target. Row order is preserved. These positional selections depend on the original header order; rearranging or appending columns can silently change the model's meaning. No such change was made.

## Integrity checks

The notebook's saved `info()`, `describe()`, `isnull().sum()` and `duplicated().sum()` outputs (cells 7, 9, 11, 13) agree with a read-only parse of the tracked file.

| Check | TV | Radio | Newspaper | Sales |
|---|---:|---:|---:|---:|
| Numeric observations | 200 | 200 | 200 | 200 |
| Blank values | 0 | 0 | 0 | 0 |
| Non-finite values | 0 | 0 | 0 | 0 |
| Negative values | 0 | 0 | 0 | 0 |
| Minimum | 0.7 | 0.0 | 0.3 | 1.6 |
| Maximum | 296.4 | 49.6 | 114.0 | 27.0 |

There are **zero duplicate complete four-column records**. This rules out exact repeated complete records crossing the split in this file. Repeated single-channel spend values can still occur, and the absence of entity/time identifiers prevents checking whether different rows concern the same campaign, market, or period. Nonnegative, finite values are a basic integrity result, not proof that the expenditures are economically valid or representative.

## Preparation and limitations

The advertising notebook does not impute, drop rows, deduplicate, scale, encode categories, transform the target, remove outliers or fit a preprocessing pipeline. Its missing-value and duplicate operations are checks only. It selects one raw feature, then splits, then fits.

The 200 rows are a modest educational sample with undocumented sampling. There is no temporal or group-aware evaluation, causal assignment, external validation, or population sampling evidence. Original units and usage rights must be established before translating the model into operational spending decisions.

## Separate housing artifact

`Multiple_Linear_Regression_Project.ipynb` loads `AmesHousing.csv`, which is **not tracked**, and targets `SalePrice`. Its saved data summary reports 2,930 rows and 82 columns. Those saved observations are not a second advertising dataset and cannot establish integrity of the absent raw housing file. The advertising CSV is not a substitute for it.
