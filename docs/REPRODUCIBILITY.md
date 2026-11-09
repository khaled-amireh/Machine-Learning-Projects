# Reproduction boundaries and environment guidance

## Inspect the original evidence without training

Read the original notebook on GitHub or open it in Jupyter and inspect its saved cells without executing them. Documentation charts are exact copies of saved PNGs. The [notebook guide](NOTEBOOK_GUIDE.md), [metric record](METRICS.md) and [audit](CODE_AUDIT.md) identify where each claim comes from.

This task did not run notebook training, generate predictions, regenerate figures, install project dependencies, or save notebooks. Index-only splitting and descriptive CSV/metric consistency checks do not recreate model results.

## Advertising setup

```bash
git clone https://github.com/khaled-amireh/Advertising_Sales_Prediction.git
cd Advertising_Sales_Prediction
python -m venv .venv
```

On macOS/Linux installations with only `python3`, replace `python` with `python3` in the environment-creation command. After activation, `python` should point to the environment.

| Shell | Activation command |
|---|---|
| Windows PowerShell | `.\.venv\Scripts\Activate.ps1` |
| Windows Command Prompt | `.venv\Scripts\activate.bat` |
| macOS/Linux bash or zsh | `source .venv/bin/activate` |

If PowerShell blocks activation under the machine's existing policy, activation is optional: call `.\.venv\Scripts\python.exe` explicitly for the following pip and notebook commands. No execution-policy or Git configuration change is needed.

```bash
python -m pip install numpy pandas matplotlib scikit-learn notebook
python -m notebook Simple_Linear_Regression_Project.ipynb
```

All listed libraries correspond to original imports, with `notebook` added as the interactive interface. No `requirements.txt` exists; `pip install -r requirements.txt` would fail. No dependency file was added or changed. Creating the example environment would be a user action after this documentation task, not a tracked repository artifact.

`Advertising.csv` is tracked at the root. Cell 4 reads that exact case-sensitive filename; launch from the root or set Jupyter's working directory accordingly. No `data/`, `notebooks/` or executable `.py` entry point exists. The `Sales` column must remain last and input columns must retain their original order for current positional selections.

## Historical versus newly installed environment

Both notebooks' `metadata.language_info.version` is `3.11.9`. Their saved metadata does not establish NumPy, pandas, Matplotlib, scikit-learn or Jupyter versions, and no lockfile records them. Python 3.11.9 is an observed historical clue, not a tested compatibility matrix. An unpinned install resolves available compatible releases; it cannot guarantee byte-identical numerical outputs or rendered figures.

The housing notebook uses `OneHotEncoder(sparse_output=False)`, so an environment exposing that parameter is required. No exact historical scikit-learn release can be inferred from that argument alone. Imports of `SimpleImputer` and `LabelEncoder` in that notebook do not mean they are used: actual imputation uses pandas fills and actual encoding uses `ColumnTransformer` with `OneHotEncoder`.

## Future controlled execution

A future owner-authorized reproduction can restart the kernel and execute cells in order, using the repository root as working directory and recording package versions. **That action trains models. It was not performed here.** Saving the notebook after execution would alter protected outputs/metadata, so preserve the original evidence separately before any future experiment.

The advertising workflow has fixed split parameters, but AUD-01's misleading plot arrays and AUD-02's manual comparison constants remain in the original code. A new run does not automatically repair either issue. The final shared variables refer to the Newspaper block; out-of-order execution can relabel results (AUD-05).

## Housing is independently blocked

`Multiple_Linear_Regression_Project.ipynb` reads `AmesHousing.csv`, targets `SalePrice`, and is not a combined advertising experiment. Its raw CSV is absent. Recover the exact original file and document its provenance, permissions and checksum before claiming to reproduce its saved results. The name and saved 2,930-row summary do not identify a verified download. This guide intentionally does not invent a substitute URL.

Even after recovering the file, its source learns imputation statistics and encoder categories before the split (AUD-03). Recovering input reproduces the workflow's availability; establishing a valid untouched holdout requires a separate corrected experiment. Housing MAE/MSE/RMSE and R² remain outside the advertising model comparison.

## License and operational boundaries

No tracked license was found. A public repository or an old MIT badge is not evidence of a license grant. Dataset publisher, scaling and redistribution terms are also undocumented. The README does not assert a software license or convert recorded sales units into business currency.

No deployment, service, trained-model export, API, dependency installation, or Git push was performed during this task. The deliverable is documentation, one original static banner, unchanged copies of authentic embedded chart bytes, and local commits.
