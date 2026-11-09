# Repository evidence ledger

Inspection date: 2026-11-09 (Asia/Amman). Evidence is the local checkout, not a newly executed experiment.

## Starting state

- Repository: `https://github.com/khaled-amireh/Advertising_Sales_Prediction`
- Branch: `main`
- HEAD: `3b26f38f7460b81dbbc6c5c198349988e8fc0912`
- `git status --porcelain=v1`: empty; no pre-existing user modifications or staged changes.
- Tracked files: `Advertising.csv`, `Multiple_Linear_Regression_Project.ipynb`, `README.md`, `Simple_Linear_Regression_Project.ipynb`.
- No tracked Python scripts, dependency manifest, license, model artifact, standalone plot, `data/`, or `notebooks/` directory existed.
- No `AGENTS.md` was found in the checkout or its checked ancestor directories.

## Baseline SHA-256

The three analytical files below are protected in full, including notebook metadata and embedded outputs. The original README hash is a historical reference; README changes are authorized.

| File | Original bytes | SHA-256 | Protection |
|---|---:|---|---|
| `Advertising.csv` | 4063 | `5c116d5139adeab303b95191c96dc52376f488c94bb505a9173dc08f9a528787` | Byte-for-byte |
| `Multiple_Linear_Regression_Project.ipynb` | 11371264 | `da5a014043c046823562df5557f7a66fd356c39ff3f2cbec43fcedadb375ac36` | Byte-for-byte |
| `Simple_Linear_Regression_Project.ipynb` | 429585 | `a3ae1a43e1b79134295d1ba9318a9fc4c4681ba11eaa35b9cc4d7a095a2c4b7d` | Byte-for-byte |
| `README.md` | 6838 | `d86cc2412c1e84b5d4f3cbf8a3efe165c82c76301f18abcb9abc9812cac9c7e6` | Historical reference |

## Inspection method

Read every notebook cell's source and metadata, inspected saved text and structured outputs, inventoried embedded PNGs, and parsed the CSV without executing notebook cells. Large saved matrices were inspected structurally rather than printed in full. Dataset integrity checks are descriptive checks, not model fitting. No training, prediction generation, plot regeneration, dependency installation, or notebook execution is part of this audit.

Notebook references throughout the documentation use **one-based physical cell positions**, counting markdown and code cells. They are not `In [n]` execution counts. Cell IDs provide an additional stable reference.

## Verified analytical inventory

| Artifact | Evidence |
|---|---|
| Advertising data | 200 rows; ordered columns `TV`, `Radio`, `Newspaper`, `Sales`; all numeric, finite and nonnegative; no blank values or duplicate complete records |
| Advertising notebook | 67 cells; saved Python metadata `3.11.9`; three separate default `LinearRegression()` fits |
| Holdout | Cells 18, 33, 48: `test_size=0.2, random_state=1`; unchanged row order and target; 160 training / 40 test observations per channel |
| Evaluation | Cells 28, 43, 58: MSE, square-root MSE and R² from `y_test, y_pred`; no advertising MAE |
| Comparison | Cell 61 contains manually entered metric constants matching the individual saved metric streams; cells 63, 65, 67 contain bar charts |
| Figures | Nine saved PNG outputs: cells 24, 26, 39, 41, 54, 56, 63, 65, 67; no separate original image files |
| Companion notebook | 26 cells; loads absent `AmesHousing.csv` and predicts `SalePrice`; not an advertising multivariable experiment |
| Companion evaluation | Cell 25 saves house-price R², MAE, MSE and RMSE; these are excluded from advertising comparisons |

## Saved advertising results

| Channel | MSE | RMSE | R² | Cell / ID |
|---|---:|---:|---:|---|
| TV | 10.85934532560827 | 3.2953520791575928 | 0.41535307148347855 | 28 / `d20751ec` |
| Radio | 11.940633086605168 | 3.455522114906106 | 0.35713855215895074 | 43 / `16a7e974` |
| Newspaper | 21.855358682807495 | 4.674971516791038 | -0.17665180933129299 | 58 / `019add50` |

These are transcriptions of saved outputs. No independent refit has validated them. The saved ranking is TV, Radio, Newspaper on this holdout only.

## Claims requiring correction

| Original README claim | Verified correction |
|---|---|
| MIT license badge | No license file is tracked; remove license assertion |
| Python 3.8+ support | Not tested or specified; notebook metadata records Python 3.11.9 |
| Nested data/notebook paths and `requirements.txt` | All four original files are at repository root; manifest is absent |
| Hyphenated clone URL | Configured remote uses `Advertising_Sales_Prediction` |
| Which channel “drives sales” | Predictive association does not establish a causal effect |
| All testing charts show test observations | Radio cell 41 and Newspaper cell 56 scatter training observations |
| A future combined advertising model likely outperforms | Unmeasured hypothesis; existing multiple-regression notebook concerns housing |

## Evidence boundaries

The CSV has no publisher, collection protocol, units, date, geographic identifiers, or attribution metadata. Its filename and familiar column names do not establish original provenance. No causal, currency, ROI, or population-generalization claim can be verified here. Saved execution counts increase within each notebook, but a clean-kernel run and the complete original software environment remain unverified.
