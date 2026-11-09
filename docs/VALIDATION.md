# Documentation validation and delivery record

Date: 2026-11-09 (Asia/Amman). Starting branch: `main`. Starting HEAD: `3b26f38f7460b81dbbc6c5c198349988e8fc0912`. Starting working tree and index were clean.

## Delivery scope

- A 17-section [Advertising Intelligence README](../README.md) with an evidence-led overview, dataset dictionary, independent-channel architecture, exact experiment metrics, authentic visualizations, limitations and working-path setup instructions.
- One original [1200 × 400 SVG banner](../images/advertising-intelligence-banner.svg), static and self-contained, with accessible title/description and no external fonts, assets or scripts.
- [Repository evidence and hashes](REPOSITORY_EVIDENCE.md), [dataset notes](DATASET.md), [notebook guide](NOTEBOOK_GUIDE.md), [methodology](METHODOLOGY.md), [metrics](METRICS.md), [figure provenance](FIGURES.md), [code audit](CODE_AUDIT.md), [reproduction guide](REPRODUCIBILITY.md), and this validation record.
- Nine PNG documentation copies decoded directly from original embedded outputs. They preserve every original PNG byte, including the two mislabeled figures.
- Fifteen meaningful local documentation/asset commits. No empty commits, history rewrites, altered commit dates, Git configuration changes, push or deployment commands were used.

The finished tree contains 23 tracked files: four original files (README revised), nine new Markdown documentation files, nine copied original PNG outputs and one new SVG. No executable scripts, automated tests, dependency manifests, model files or workflows were added.

## Original-file protection

| Protected file | Baseline SHA-256 | Final result |
|---|---|---|
| `Advertising.csv` | `5c116d5139adeab303b95191c96dc52376f488c94bb505a9173dc08f9a528787` | Identical |
| `Multiple_Linear_Regression_Project.ipynb` | `da5a014043c046823562df5557f7a66fd356c39ff3f2cbec43fcedadb375ac36` | Identical |
| `Simple_Linear_Regression_Project.ipynb` | `a3ae1a43e1b79134295d1ba9318a9fc4c4681ba11eaa35b9cc4d7a095a2c4b7d` | Identical |

SHA-256 checks were repeated before each subsequent commit after recording the baseline and again during final verification. Original CSV, notebook sources, JSON formatting, metadata, configurations, saved text, estimator displays and embedded figures are byte-for-byte unchanged. No separate original scripts, dependency manifests, license or standalone plots existed to modify.

## Validation results

| Check | Result and scope |
|---|---|
| README sections | Exactly 17 numbered second-level case-study sections, ordered 01–17 |
| Navigation | Every local section link resolves to its actual GitHub-style heading anchor |
| Relative links/images | All targets exist; original filenames and case match; figure/document links resolve from their own directories |
| Tracked tree | README tree matches `git ls-files` for the finished deliverable |
| Markdown | Balanced fenced blocks; consistent table column counts; no trailing whitespace |
| Mermaid | Parsed and rendered successfully with Mermaid 11 in an isolated headless Chrome page; all three independent branches are represented |
| Banner | Valid SVG XML; no script, remote assets, embedded raster or animation; title/description present; reviewed at 1200 px and 390 px widths |
| Original charts | All nine inspected visually and compared byte-for-byte with their notebook PNG outputs; provenance hashes recorded |
| Saved model values | Exact per-channel stdout agrees with cell 61 constants; RMSE/MSE and R²/test-target-variation arithmetic consistent |
| Split evidence | Index-only check: 160 training / 40 test, disjoint positions; identical original split calls for all channels |
| Installation paths | Correct underscored clone URL, actual root-level notebook/CSV, both activation styles and directly imported packages documented |
| Reproduction scope | Commands inspected, not executed as a clean-install experiment; original package versions unavailable; missing housing dataset disclosed |
| Allowed changes | Only README, new `docs/` documentation/assets and the new banner; original analytical files absent from the change set |
| Git whitespace | `git diff --check` against starting HEAD passes |
| Local completion | Finalization is the fifteenth commit; clean-tree, tracked-banner, commit-count and protected-hash checks are repeated after that commit |

Temporary visual QA files and browser profiles are outside the repository; they are not deliverables. Browser checks rendered documentation only, not scientific plots or notebook code. No project environment or dependencies were installed.

## Public-link checks

Read-only HTTP GET checks returned **200** for the repository, author GitHub profile, portfolio, all five badge URLs and each scikit-learn reference linked from the documentation. Redirects were followed, including the portfolio's trailing slash. These are point-in-time checks, not an uptime guarantee. GitHub repository cloning itself was not repeated because the working checkout and remote already establish the path.

Technical reference links are primary documentation: [LinearRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html), [R²](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html), [train/test splitting](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html), and [preprocessing leakage](https://scikit-learn.org/stable/common_pitfalls.html). Their current versions do not establish the notebooks' historical package versions.

## Audit outcome and remaining uncertainty

The [audit](CODE_AUDIT.md) contains **0 Critical / 1 High / 3 Medium / 1 Low** findings: three Confirmed, two Potential. The High issue is full-data preprocessing in the separate housing notebook. Advertising test-scatter errors are visual; numerical metric calls are correct in inspected source. Manual constants and shared mutable state are potential future consistency risks, with no current saved numerical mismatch demonstrated.

Advertising provenance, real-world scaling, sampling/group independence, residual assumptions and ranking stability remain unverified. Exact advertising prediction arrays are not saved numerically, so a full independent score reconstruction requires a future experiment. The housing input and original dependency versions remain unavailable. These are transparent limits, not automatically corrected code.

## Inspect the local commits

```bash
git log --reverse --format="%h %s" 3b26f38f7460b81dbbc6c5c198349988e8fc0912..HEAD
git diff --stat 3b26f38f7460b81dbbc6c5c198349988e8fc0912 HEAD
git diff --check 3b26f38f7460b81dbbc6c5c198349988e8fc0912 HEAD
git status --short
```

The log includes this final validation commit without requiring a self-referential hash inside its own contents. Publishing remains with the repository owner. **Nothing was pushed or deployed.**
