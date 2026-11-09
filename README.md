<div align="center">

![Advertising Intelligence: understanding advertising spend and sales through machine learning](images/advertising-intelligence-banner.svg)

# ADVERTISING INTELLIGENCE

### Understanding Advertising Spend and Sales Through Machine Learning

![Python](https://img.shields.io/badge/Python-notebook-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-arrays-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-1D4ED8?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-linear_regression-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**200 observations ? 3 independent predictors ? 1 shared holdout design**

[Overview](#01-executive-overview) ? [Business problem](#02-the-business-problem) ? [Objectives](#04-project-objectives) ? [Author](#17-future-roadmap-author-and-credits)

</div>

## 01 Executive Overview

How much can a single advertising channel tell us about sales? This case study compares three separate **Simple Linear Regression** models: **TV ? Sales**, **Radio ? Sales**, and **Newspaper ? Sales**. Each uses the same 200-row dataset and an 80/20 split with `random_state=1`.

The saved holdout results rank **TV first** (R? **0.415353**), **Radio second** (R? **0.357139**) and **Newspaper third** (R? **?0.176652**). TV has the lowest saved MSE and RMSE; Newspaper performs worse than a constant prediction equal to the test-target mean under R?'s definition. This is evidence about one predictive experiment, not proof of channel effectiveness or causal return on spend.

> **Evidence standard:** Results are transcribed from existing notebook outputs. Documentation work did not execute training or regenerate charts. See the [repository evidence and original hashes](docs/REPOSITORY_EVIDENCE.md).

The advertising implementation is [Simple_Linear_Regression_Project.ipynb](Simple_Linear_Regression_Project.ipynb). The companion [Multiple_Linear_Regression_Project.ipynb](Multiple_Linear_Regression_Project.ipynb) predicts **Ames house prices** from an untracked dataset; it is not a combined advertising model and contributes no advertising results.

## 02 The Business Problem

Marketing teams need to understand how recorded advertising expenditure relates to sales before evaluating budget scenarios. A single-channel model offers an interpretable baseline: given one spend variable, how well does a straight line predict the observed sales target on held-out rows?

Comparing channels under a shared evaluation design helps identify useful standalone predictive signals. It cannot determine an optimal budget, incremental sales, revenue uplift, or ROI. The data has no documented experiment, campaign chronology, pricing, or control variables. Correlated spending, omitted influences and an unknown collection process limit business conclusions.

## 04 Project Objectives

- Build one interpretable baseline for each of `TV`, `Radio` and `Newspaper`.
- Keep the target, split ratio and random seed consistent across experiments.
- Compare held-out errors and explained variance using saved notebook evidence.
- Examine authentic fitted-line plots while documenting their labeling limitations.

Each model receives **one feature**, not all three. Combining channels, estimating interactions and optimizing budgets would be separate future experiments. The current work provides an educational predictive baseline and an auditable account of its limitations.

## 17 Future Roadmap, Author and Credits

**Khaled Amireh** ? [GitHub](https://github.com/khaled-amireh) ? [Portfolio](https://portfolio-1kpn.onrender.com)

Built with Python, pandas, NumPy, Matplotlib and scikit-learn. No license file is present in the tracked repository; no license grant is asserted here. The original dataset publisher and redistribution terms are not documented in the checkout.
