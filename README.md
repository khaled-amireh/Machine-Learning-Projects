<div align="center">

![Advertising Intelligence: understanding advertising spend and sales through machine learning](images/advertising-intelligence-banner.svg)

# ADVERTISING INTELLIGENCE

### Understanding Advertising Spend and Sales Through Machine Learning

![Python](https://img.shields.io/badge/Python-notebook-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-arrays-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-1D4ED8?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-linear_regression-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**200 observations · 3 independent predictors · 1 shared holdout design**

[Overview](#01-executive-overview) · [Dataset](#03-dataset-intelligence) · [Workflow](#07-machine-learning-architecture) · [Experiments](#09-model-experiments) · [Results](#11-channel-comparison)

[Visual analysis](#12-regression-visual-analysis) · [Audit](#14-reliability-and-limitations) · [Repository](#15-repository-structure) · [Reproduce](#16-installation-and-reproduction) · [Roadmap and author](#17-future-roadmap-author-and-credits)

</div>

## 01 Executive Overview

How much can a single advertising channel tell us about sales? This case study compares three separate **Simple Linear Regression** models: **TV → Sales**, **Radio → Sales**, and **Newspaper → Sales**. Each uses the same 200-row dataset and an 80/20 split with `random_state=1`.

The saved holdout results rank **TV first** (R² **0.415353**), **Radio second** (R² **0.357139**) and **Newspaper third** (R² **−0.176652**). TV has the lowest saved MSE and RMSE; Newspaper performs worse than a constant prediction equal to the test-target mean under R²'s definition. This is evidence about one predictive experiment, not proof of channel effectiveness or causal return on spend.

> **Evidence standard:** Results are transcribed from existing notebook outputs. Documentation work did not execute training or regenerate charts. See the [repository evidence and original hashes](docs/REPOSITORY_EVIDENCE.md).

The advertising implementation is [Simple_Linear_Regression_Project.ipynb](Simple_Linear_Regression_Project.ipynb). The companion [Multiple_Linear_Regression_Project.ipynb](Multiple_Linear_Regression_Project.ipynb) predicts **Ames house prices** from an untracked dataset; it is not a combined advertising model and contributes no advertising results.

## 02 The Business Problem

Marketing teams need to understand how recorded advertising expenditure relates to sales before evaluating budget scenarios. A single-channel model offers an interpretable baseline: given one spend variable, how well does a straight line predict the observed sales target on held-out rows?

Comparing channels under a shared evaluation design helps identify useful standalone predictive signals. It cannot determine an optimal budget, incremental sales, revenue uplift, or ROI. The data has no documented experiment, campaign chronology, pricing, or control variables. Correlated spending, omitted influences and an unknown collection process limit business conclusions.

## 03 Dataset Intelligence

The notebook loads the tracked, root-level [Advertising.csv](Advertising.csv) with `pd.read_csv("Advertising.csv")` (cell 4). It contains **200 observations and four columns**, in the exact order below.

| Column | Role | Type in saved output | Observed range | Unit evidence |
|---|---|---|---:|---|
| `TV` | Single-channel input | `float64` | 0.7–296.4 | Expenditure scale unspecified |
| `Radio` | Single-channel input | `float64` | 0.0–49.6 | Expenditure scale unspecified |
| `Newspaper` | Single-channel input | `float64` | 0.3–114.0 | Expenditure scale unspecified |
| `Sales` | Continuous target | `float64` | 1.6–27.0 | Sales scale unspecified |

Saved validation reports **zero null values** in every column and **zero duplicate rows** (cells 7–13). A read-only CSV check also found all values numeric, finite and nonnegative. Zero Radio spend is present and is not treated as missing.

**Provenance boundary:** the verified immediate source is this repository's CSV. Its original publisher, collection process, geography, currency and scaling factors are not documented. Familiar column names alone do not verify an upstream source. Errors below use the CSV's sales scale; they are not asserted to represent dollars or thousands of products. See the [dataset evidence and dictionary](docs/DATASET.md).

## 04 Project Objectives

- Build one interpretable baseline for each of `TV`, `Radio` and `Newspaper`.
- Keep the target, split ratio and random seed consistent across experiments.
- Compare held-out errors and explained variance using saved notebook evidence.
- Examine authentic fitted-line plots while documenting their labeling limitations.

Each model receives **one feature**, not all three. Combining channels, estimating interactions and optimizing budgets would be separate future experiments. The current work provides an educational predictive baseline and an auditable account of its limitations.

## 05 Exploratory Data Analysis

Exploration begins with schema inspection, descriptive statistics, per-column null counts and a duplicate-row count (cells 7, 9, 11, 13). The saved summaries show substantial variation in all three recorded advertising features and the sales target; they do not establish cause and effect.

After fitting, the notebook plots sales against each single input with an overlaid fitted line, then compares R², MSE and RMSE in bar charts. These are model visualizations rather than a separate pre-fit correlation study. There is no saved correlation matrix, pairplot, distribution study, residual plot, or formal outlier test. Radio and Newspaper figures titled “Testing Set” use training points; see the cell inventory before interpreting them.

The [notebook guide](docs/NOTEBOOK_GUIDE.md) maps the actual checks, experiments and visual outputs without requiring any cell execution.

## 06 Data Preparation

The implemented order is **load → inspect → select raw feature and target → split → fit**. Missingness and duplicate operations only report counts. No rows are removed, no values are imputed, and no scaling, encoding, target transformation or scikit-learn `Pipeline` is implemented for advertising.

For TV, Radio and Newspaper, `iloc[:,[0]]`, `iloc[:,[1]]` and `iloc[:,[2]]` respectively produce one-column feature arrays. `iloc[:,-1]` selects `Sales` as the one-dimensional target. Every split calls `train_test_split(X, y, test_size=0.2, random_state=1)`, giving **160 training rows and 40 test rows**. Matching lengths, row order and split parameters imply the same held-out observations across channels.

Validation inspects the full dataset before the split but fits no data-dependent transformation. This is different from the companion housing notebook, whose pre-split imputation and encoding create an evaluation concern described in the audit.

## 07 Machine Learning Architecture

```mermaid
flowchart TD
    A["Advertising.csv"] --> B["Inspect 200 rows and 4 columns"]
    B --> T["TV and Sales"]
    B --> R["Radio and Sales"]
    B --> N["Newspaper and Sales"]
    T --> TS["Split 80/20; seed 1"]
    R --> RS["Split 80/20; seed 1"]
    N --> NS["Split 80/20; seed 1"]
    TS --> TF["Fit TV LinearRegression"]
    RS --> RF["Fit Radio LinearRegression"]
    NS --> NF["Fit Newspaper LinearRegression"]
    TF --> TP["Test predictions and metrics"]
    RF --> RP["Test predictions and metrics"]
    NF --> NP["Test predictions and metrics"]
    TP --> C["Manual comparison table and bars"]
    RP --> C
    NP --> C
    TF --> V["Saved fitted-line plots"]
    RF --> V
    NF --> V
```

These are three independent single-feature fits, each using 160 training and 40 test rows. Metrics are MSE, RMSE and R². The comparison table is manually populated after evaluation, and plots do not feed into metric calculations. Radio and Newspaper test-titled plots use training points. No combined advertising regressor is present.

## 08 Simple Linear Regression

Each block constructs `LinearRegression()` without custom parameters and fits `reg.fit(X_train, y_train)`. With one predictor, ordinary least squares estimates the line:

$$\widehat{Sales} = \beta_0 + \beta_1 x$$

The coefficient describes the fitted change in predicted sales scale for a one-unit increase in that channel's recorded scale. The intercept is the fitted prediction at zero spend; it is not a measured no-advertising sales baseline. Neither parameter is a causal effect. Coefficient and intercept values are not printed in the saved advertising outputs and are not invented here. Predictions come from `reg.predict(X_test)`.

A useful linear conditional mean, representative independent observations and stable relationships matter for generalization. Constant error variance and approximately normal errors matter particularly for conventional uncertainty estimates; the notebook does not test these assumptions or estimate intervals. Least squares can be sensitive to influential points, and extrapolating outside the observed spend range is unvalidated. See the [methodology notes](docs/METHODOLOGY.md).

## 09 Model Experiments

### TV Advertising

**Input:** `TV`, column 0. **Estimator:** default `LinearRegression()`. **Split:** 160 train / 40 test, seed 1. Cells 16–28 contain selection, fitting, prediction, charts and evaluation.

| Saved metric | Value |
|---|---:|
| MSE | 10.85934532560827 |
| RMSE | 3.2953520791575928 |
| R² | 0.41535307148347855 |

![Original TV test scatter and training-fitted regression line, saved in cell 26](docs/figures/tv-test.png)

The original test figure uses `X_test, y_test` for red points and the training-fitted line evaluated at training coordinates. TV has the strongest saved holdout fit among the three single-channel models, with substantial unexplained variation. Its R² is a regression score, not classification accuracy. The [original training figure](docs/figures/tv-train.png) is also preserved as a verbatim copy of its embedded output.

### Radio Advertising

**Input:** `Radio`, column 1. **Estimator:** default `LinearRegression()`. **Split:** 160 train / 40 test, seed 1. Cells 31–43 contain the experiment.

| Saved metric | Value |
|---|---:|
| MSE | 11.940633086605168 |
| RMSE | 3.455522114906106 |
| R² | 0.35713855215895074 |

![Original Radio training scatter and fitted line, saved in cell 39](docs/figures/radio-train.png)

Radio ranks second on the shared holdout. Its training chart shows a positive fitted slope with considerable vertical scatter, which does not establish a causal response to increased radio spend.

> **Visualization defect:** the [original figure titled “Testing Set”](docs/figures/radio-test-labeled.png) (cell 41) scatters `X_train, y_train`, so it does not visualize the holdout. The numerical metrics in cell 43 still use `y_test, y_pred`. The figure is preserved without correction.

### Newspaper Advertising

**Input:** `Newspaper`, column 2. **Estimator:** default `LinearRegression()`. **Split:** 160 train / 40 test, seed 1. Cells 46–58 contain the experiment.

| Saved metric | Value |
|---|---:|
| MSE | 21.855358682807495 |
| RMSE | 4.674971516791038 |
| R² | -0.17665180933129299 |

![Original Newspaper training scatter and fitted line, saved in cell 54](docs/figures/newspaper-train.png)

Newspaper has the largest saved prediction errors and a negative holdout R². Its modest upward fitted training line does not translate into useful test performance relative to the test-mean reference underlying R². This does not prove newspaper advertising has no business value.

> **Visualization defect:** the [original figure titled “Testing Set”](docs/figures/newspaper-test-labeled.png) (cell 56) also scatters training data. Cell 58 evaluates test predictions correctly in source. No genuine Newspaper holdout scatter is saved in this notebook.

## 10 Model Evaluation

Cells 28, 43 and 58 compute `mean_squared_error(y_test, y_pred)`, `np.sqrt(mse)` and `r2_score(y_test, y_pred)`. **MAE is not implemented for advertising**; the housing notebook's MAE belongs to another target and dataset.

| Metric | Interpretation | Scale |
|---|---|---|
| MSE | Average squared test prediction error; lower is better | Squared recorded Sales units |
| RMSE | Square root of MSE; emphasizes larger errors | Recorded Sales units, whose real-world scaling is undocumented |
| R² | `1 - squared error / test-target total variation`; higher is better | Dimensionless; may be negative |

R² is **not a classification accuracy percentage**. A negative value means greater squared error than predicting the test-target mean for every observation. That reference is part of the score definition, not a separately fitted deployable baseline. No MAE, confidence interval or cross-validated result is fabricated.

Read-only consistency checks found that each saved RMSE squares to its MSE, each saved R² agrees with its MSE and the shared test-target variation, and the comparison constants exactly match the saved per-model streams. These checks do not reconstruct unsaved advertising predictions. See the [metric evidence](docs/METRICS.md).

## 11 Channel Comparison

| Shared-holdout rank | Channel | Saved R² | Saved MSE | Saved RMSE |
|---:|---|---:|---:|---:|
| 1 | **TV** | **0.415353** | **10.859345** | **3.295352** |
| 2 | Radio | 0.357139 | 11.940633 | 3.455522 |
| 3 | Newspaper | -0.176652 | 21.855359 | 4.674972 |

Values are rounded to six decimals here; exact saved values appear in each experiment. All channels use the same target rows and split settings, supporting this within-holdout comparison. The table in notebook cell 61 is **manually entered** and agrees with those outputs today; it would need review after any future experiment.

TV leads on all three saved metrics, followed by Radio. Newspaper's negative R² indicates poor performance under this evaluation. There is no repeated-split uncertainty estimate or statistical test establishing a stable TV–Radio ranking, and no evidence that reallocating budget to TV would cause more sales.

## 12 Regression Visual Analysis

![Original saved comparison of holdout R-squared values](docs/figures/comparison-r2.png)

The original comparison bars agree with the saved metric table: TV and Radio have positive R², while Newspaper falls below zero. [MSE](docs/figures/comparison-mse.png) and [RMSE](docs/figures/comparison-rmse.png) charts show the same ordering, with lower errors favoring TV on this holdout.

The fitted-line plots show observed Sales against channel expenditure, **not predicted-versus-actual scatterplots**. Red points are observed targets; blue lines are training-fitted predictions at training inputs. TV's test scatter visibly retains substantial spread around the line. Radio and Newspaper only have valid training scatters saved, despite their additional “Testing Set” titles.

No residual plot or formal outlier diagnostic is available. Vertical separation from a fitted line suggests prediction errors, but these charts alone cannot establish normal errors, constant variance, or which observations are influential. The [figure provenance and reading guide](docs/FIGURES.md) identifies all nine unchanged embedded PNG copies and their source cells.

## 13 Technical Decisions and Trade-Offs

| Implemented choice | Benefit | Trade-off |
|---|---|---|
| One raw feature per fit | Easy to explain and inspect | Omits other channels and interactions |
| Ordinary least squares with intercept | Simple interpretable baseline | Straight-line mean; sensitive to influential observations |
| Shared 80/20 holdout and seed 1 | Comparable test rows across channels | Only 40 test rows; ranking uncertainty is not quantified |
| MSE, RMSE and R² | Error magnitude plus relative fit | No per-group errors, intervals or external evaluation |
| Notebook-based workflow | Readable saved narrative and charts | Shared mutable variables and manually entered comparison values |

No hyperparameter search, regularization, cross-validation or deployment is implemented. The simplicity makes the learning workflow inspectable; it does not make the model production-validated.

## 14 Reliability and Limitations

| Evidence category | Assessment |
|---|---|
| Confirmed advertising correctness issue | Radio and Newspaper “Testing Set” plots display training observations; the metric calls use test targets and predictions |
| Potential maintenance risks | Manual comparison constants and reused notebook variables can become inconsistent during future interactive edits |
| Separate housing concern | Data-dependent imputation and encoding occur before splitting; `AmesHousing.csv` is missing |
| Methodological limits | 200 observations, one 40-row holdout, no cross-validation or intervals; linear assumptions and influence are untested |
| Data and business limits | Original units, provenance, sampling and entity/time independence are undocumented; causal effects and ROI are unidentified |

There is no confirmed advertising target leakage, feature/target misalignment or metric-formula error in the inspected source. Saved results are internally consistent, but historical predictions cannot be independently reconstructed from outputs alone without a fresh experiment. The shared holdout supports comparison within this run; it does not prove the ranking will persist in new data. No overfitting or underfitting diagnosis is established by a train–test error analysis, because training metrics are not saved.

The [complete read-only code audit](docs/CODE_AUDIT.md) records **0 Critical, 1 High, 3 Medium and 1 Low** findings, including potential risks and reproducibility issues. The High finding concerns housing preprocessing, not the advertising fits. Original analytical artifacts remain unchanged.

## 15 Repository Structure

The complete tracked file tree after documentation work is:

```text
Advertising_Sales_Prediction/
|-- docs/
|   |-- figures/
|   |   |-- comparison-mse.png
|   |   |-- comparison-r2.png
|   |   |-- comparison-rmse.png
|   |   |-- newspaper-test-labeled.png
|   |   |-- newspaper-train.png
|   |   |-- radio-test-labeled.png
|   |   |-- radio-train.png
|   |   |-- tv-test.png
|   |   `-- tv-train.png
|   |-- CODE_AUDIT.md
|   |-- DATASET.md
|   |-- FIGURES.md
|   |-- METHODOLOGY.md
|   |-- METRICS.md
|   |-- NOTEBOOK_GUIDE.md
|   |-- REPOSITORY_EVIDENCE.md
|   |-- REPRODUCIBILITY.md
|   `-- VALIDATION.md
|-- images/
|   `-- advertising-intelligence-banner.svg
|-- Advertising.csv
|-- Multiple_Linear_Regression_Project.ipynb
|-- README.md
`-- Simple_Linear_Regression_Project.ipynb
```

The two original notebooks and CSV remain at the root. `docs/figures/` contains unchanged copies of existing embedded PNGs for documentation, and `images/` contains the new original banner. There is no `requirements.txt`, `LICENSE`, `data/`, `notebooks/`, model export, executable script or CI workflow. See the [validation record](docs/VALIDATION.md) for artifact and hash checks.

## 16 Installation and Reproduction

Clone the repository and work from its root:

```bash
git clone https://github.com/khaled-amireh/Advertising_Sales_Prediction.git
cd Advertising_Sales_Prediction
python -m venv .venv
```

Activate on **Windows PowerShell**:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on **macOS/Linux**:

```bash
source .venv/bin/activate
```

Install the directly imported libraries and a notebook interface, then open the actual notebook:

```bash
python -m pip install numpy pandas matplotlib scikit-learn notebook
python -m notebook Simple_Linear_Regression_Project.ipynb
```

On systems exposing only `python3`, use `python3` for virtual-environment creation. [Advertising.csv](Advertising.csv) is already tracked; no dataset download is needed. Keep the notebook working directory at the repository root so its relative CSV path resolves.

**Environment limitation:** both notebooks record Python **3.11.9**, but package versions are not saved and no dependency manifest or lockfile exists. The install command supplies the observed dependencies; it does not recreate a verified historical environment. View the saved notebook without executing it to inspect the original evidence. A future “Restart Kernel and Run All” trains models and changes in-memory outputs; this documentation task did not run it or save notebook changes.

The housing notebook additionally needs the exact, absent `AmesHousing.csv`; substituting the advertising CSV is invalid. See [reproduction boundaries and troubleshooting](docs/REPRODUCIBILITY.md) for both notebooks.

## 17 Future Roadmap, Author and Credits

The following are **future work, not implemented advertising experiments**:

- [ ] Fit a genuine multiple-feature advertising model and evaluate channel interactions.
- [ ] Add repeated splits or cross-validation, with preprocessing fitted within training folds.
- [ ] Investigate residuals, influential records and the suitability of a linear conditional mean.
- [ ] Compare polynomial terms, Ridge and Lasso against the same evaluation design.
- [ ] Estimate predictive uncertainty and assess grouped or temporal generalization if identifiers become available.
- [ ] Resolve the [audit recommendations](docs/CODE_AUDIT.md), record dependency versions and establish dataset provenance and units.

The existing multiple-regression notebook is a housing exercise; it does not complete the advertising roadmap. No roadmap change or audit correction has been applied to the original implementation.

**Khaled Amireh** · [GitHub](https://github.com/khaled-amireh) · [Portfolio](https://portfolio-1kpn.onrender.com)

Built with Python, pandas, NumPy, Matplotlib and scikit-learn. No license file is present in the tracked repository; no license grant is asserted here. The original dataset publisher and redistribution terms are not documented in the checkout.
