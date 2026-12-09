# Black-Box Optimisation: Learning to Make Better Decisions with Limited Data

**An eight-function Bayesian optimisation capstone**  
Vivek Anand · Imperial College Business School / Emeritus AI & Machine Learning programme

> **Responsible ML documentation:** [Dataset datasheet](docs/DATASET_DATASHEET.md) · [Model card](docs/MODEL_CARD.md)  
> **Research snapshot:** 9 completed evaluation rounds · 247 verified input–output observations · 8 separate optimisation problems

## Project in plain English

Imagine trying to optimise a chemical process, engineering design or machine-learning model when every experiment takes time, and the relationship between the settings and the outcome is unknown. You can choose the settings, but you only discover how good they are after running the experiment.

That is the problem in **black-box optimisation (BBO)**. In this project I seek the maximum of **eight different unknown functions**, each starting with a small dataset and allowing just **one additional evaluated input per function, per round**. Each decision must balance:

- **Exploitation:** test near settings that already appear promising.
- **Exploration:** investigate less-understood regions that might be better.
- **Learning:** use the result—good or bad—to improve the next decision.

The objective is not only to find better scores, but to build a **transparent, evidence-based and reproducible decision process under a scarce experiment budget**. The approach resembles choices in hyperparameter tuning, engineering experiments and quantitative research, where model evaluations can be expensive.

## Contents

1. [Problem and dataset](#problem-and-dataset)
2. [How the optimiser works](#how-the-optimiser-works)
3. [Results across eight functions](#results-across-eight-functions)
4. [How the research approach evolved](#how-the-research-approach-evolved)
5. [What the experiments taught me](#what-the-experiments-taught-me)
6. [Code, documentation and reproducibility](#code-documentation-and-reproducibility)
7. [Limitations, ethics and data access](#limitations-ethics-and-data-access)

## Problem and dataset

Each function accepts a vector of continuous numbers between 0 and 1 and returns one scalar score. The goal is to **maximise each function separately**, even if the scores are negative. The equations, derivatives and global optima are hidden.

The starter data were supplied as NumPy input and output arrays. Every subsequent accepted portal evaluation adds **one paired input–output observation** for that function. Model predictions and planned queries are **not** counted as observed values.

| Function | Input dimensions | Initial observations | New evaluations through Round 9 | Total observations |
|:--|--:|--:|--:|--:|
| F1 | 2 | 10 | 9 | 19 |
| F2 | 2 | 10 | 9 | 19 |
| F3 | 3 | 15 | 9 | 24 |
| F4 | 4 | 30 | 9 | 39 |
| F5 | 4 | 20 | 9 | 29 |
| F6 | 5 | 20 | 9 | 29 |
| F7 | 6 | 30 | 9 | 39 |
| F8 | 8 | 40 | 9 | 49 |
| **Total** | — | **175** | **72** | **247** |

The eight functions have **different output scales**. Comparing raw scores across functions, or adding them together, would therefore be misleading. The data are also **adaptively sampled**: later inputs deliberately depend on earlier outcomes, so the collection is not a uniform or independent random sample.

See the [dataset datasheet](docs/DATASET_DATASHEET.md) for composition, collection, preprocessing, gaps, intended uses, redistribution rights and maintenance.

## How the optimiser works

### 1. Model what is known—and how uncertain it is

I fit a **separate Gaussian Process (GP)** surrogate to each function's observed history. The GP returns:

- `mu(x)`: the predicted mean response at candidate input `x`.
- `sigma(x)`: the predictive standard deviation **conditional on the fitted model assumptions**.

Gaussian Processes are useful with small datasets because they provide both an estimate of performance and a measure of uncertainty. However, good training fit does **not** guarantee reliable predictions away from observed points.

The primary acquisition function is **GP Upper Confidence Bound (GP-UCB)**:

```text
UCB(x) = mu(x) + kappa * sigma(x)
```

A larger `kappa` emphasises exploration; a smaller `kappa` gives more weight to predicted performance. The result is a **candidate-selection score**, not a forecast that the actual evaluation will equal the UCB value, and not a calibrated probability bound.

### 2. Search globally and locally

Rather than directly maximising an unknown function, the algorithm scores a large pool of legal candidates using the GP:

```mermaid
flowchart TD
    A["Confirmed input-output observations"] --> B["Validate, standardise outputs, fit one surrogate per function"]
    B --> C["Generate global Sobol and local candidates"]
    C --> D["Predict mean and conditional uncertainty"]
    D --> E["Rank admissible candidates with GP-UCB"]
    E --> F["Check novelty, bounds and input format"]
    F --> G["Submit one experiment per function"]
    G --> H["Record the actual result and evaluate prediction error"]
    H --> A
```

The documented research implementation typically evaluates **32,768 global Sobol points** plus **2,048 local candidates around each of three strong observations**. Boundary and one-coordinate probes are also considered for F5. Candidate scoring is inexpensive computationally; **only the submitted portal point consumes the limited evaluation budget**.

Inputs are validated before submission. Proposed inputs, conditional predictions and actual returned scores are preserved as distinct records in the private working history.

### 3. A hybrid, function-specific policy

A central lesson is that **one GP specification does not fit every black box**. The approach deliberately adapts its kernel, exploration weight and level of reliance on GP predictions.

| Functions | Main decision rule | Why |
|:--|:--|:--|
| **F1** | Empirical coordinate probing | Raw-output GP generalises poorly; local observations provide a clearer, though limited, signal |
| **F2, F3, F8** | GP-UCB with separate coordinate length scales (ARD), Matérn 5/2 | Allows different sensitivities by input coordinate; F3 remains difficult |
| **F4, F5, F7** | GP-UCB with shared-length Matérn 5/2 | Local refinement balanced against an uncertainty contribution |
| **F6** | GP-UCB with shared-length Matérn 3/2 | A less-smooth kernel was retained after a large prospective prediction error |

All GP outputs are standardised by function during fitting. The latest recorded regularisation assumption is `alpha=0.04` for F2 and `alpha=0.0025` for other GPs. These are **model settings, not independently measured noise levels**. Kernel amplitudes and length scales are refitted as observations arrive.

Linear regression, SVM/SVR, small neural networks and Expected Improvement were explored as **diagnostics or comparisons**. They did not replace GP-UCB as the principal numerical query-selection policy. F1's empirical exception is documented rather than disguised as a GP prediction.

## Results across eight functions

The table reports **actual evaluated best-so-far values**, not model-estimated maxima. It is based on the 175 initial observations and the 72 returned evaluations from nine completed rounds.

| Function | Initial best | Best after 9 completed rounds | Selected GP cross-validation NRMSE |
|:--|--:|--:|--:|
| F1 | 7.71 × 10⁻¹⁶ | **3.61667 × 10⁻⁵** | 0.7891* |
| F2 | 0.611205 | **0.741317** | 0.5413 |
| F3 | −0.034835 | **−0.017482** | 0.9015 |
| F4 | −4.025542 | **0.591711** | 0.1372 |
| F5 | 1,088.86 | **8,662.41** | 0.1026 |
| F6 | −0.714265 | **−0.071826** | 0.4384 |
| F7 | 1.364968 | **2.484386** | 0.3505 |
| F8 | 9.598482 | **9.901641** | 0.1847 |

*F1's GP score is shown as a diagnostic only: the GP is **not** used to choose its queries. NRMSE values refer to function-specific cross-validation on adaptively selected data, not independent test-set guarantees.*

![Eight panels showing actual best-observed values from the initial dataset through Round 9](assets/best_observed_progress.svg)

The most visible progress includes F5 increasing from roughly **1,089 to 8,662** (about **8×** its initial best), F4 moving from negative to positive output, and successive gains for F7. F1's very large proportional gain begins from a near-zero number; an enormous percentage would be misleading.

**Every function exceeded its own initial observed best**, but none is a proven global maximum. A stalled best-so-far curve is not proof that no better region exists.

### Optimisation performance is not the same as prediction accuracy

The project tracks both **realised improvements** and **model quality**. A query can improve the incumbent while revealing that the GP severely understated the outcome uncertainty.

For example, one F6 evaluation missed its saved forecast by about **4.91 model-predicted standard deviations**, and an earlier F2 result had a roughly **11.8-SD** diagnostic error. These ratios are evidence of model mismatch or underestimated uncertainty—not formal probabilities for unusual events. F3 also illustrates how a near-perfect training fit can coexist with weak cross-validation.

The right lesson is to separate **actual results**, **predicted means**, **uncertainty estimates** and **acquisition rankings**, and to judge future decisions with frozen one-step-ahead predictions when possible.

## How the research approach evolved

The research developed through repeated experiments and diagnostics, rather than by applying an identical recipe each week.

| Phase | Main developments |
|:--|:--|
| **Establish the baseline (Rounds 1–2)** | Inspect function scales, fit independent GPs, start GP-UCB, introduce an empirical F1 exception and broaden global/local candidate generation |
| **Improve diagnostics (Rounds 3–5)** | Compare shared vs ARD length scales, investigate regression/SVM/neural diagnostics, review validation and test F5 boundary behaviour |
| **Respond to forecast errors (Rounds 6–7)** | Review F2 regularisation and exploration settings, scrutinise prospective misses and use repeated cross-validation rather than trusting training fit |
| **Strengthen robustness (Rounds 8–9)** | Test new kernel specifications, revise F6 to a Matérn 3/2 GP, analyse search-computation budgets, and document limitations from adaptive sampling |

These interventions were made while the dataset was growing. Their timing **does not establish causal proof** that each individual change caused subsequent improvements.

## What the experiments taught me

**Exploration and exploitation cannot be fixed once and forgotten.** Successful regions deserve attention, but adaptive sampling can hide alternatives. Scoring globally generated Sobol candidates helps preserve options, though scoring more candidates is not the same as collecting more real observations.

**Model uncertainty is itself uncertain.** A small GP standard deviation is conditional on the chosen kernel, regularisation and data. Large one-step-ahead misses show why uncertainty calibration must be audited, not assumed.

**Controlled experiments can be more informative than another purely model-driven search.** F5's strong upper-corner results motivated one-coordinate boundary tests. Similar responses for several inward perturbations suggested interesting local structure, without proving a hidden formula or global symmetry.

**More data do not guarantee smooth progress.** Improvements arrived unevenly across functions and rounds. In higher dimensions, many input interactions remain essentially unseen despite increasing observation counts.

**Traceability matters as much as a good score.** A defensible experiment records the data cutoff, proposed input, selected method, model settings, predicted values if available, actual response and reason for the next change. Negative outcomes belong in the research record too.

## Code, documentation and reproducibility

The public repository contains a **selected, output-cleared notebook collection** and the two required responsible-ML documents:

| Path | Purpose |
|:--|:--|
| [`docs/DATASET_DATASHEET.md`](docs/DATASET_DATASHEET.md) | Dataset motivation, provenance, composition, collection, uses and access rights |
| [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md) | Technical model specification, evolution, performance, limitations and ethics |
| [`notebooks/01_Data_Exploration.ipynb`](notebooks/01_Data_Exploration.ipynb) | Data exploration and descriptive analysis |
| [`notebooks/02_Hybrid_Bayesian_Optimisation.ipynb`](notebooks/02_Hybrid_Bayesian_Optimisation.ipynb) | Main numerical optimisation workflow |
| [`notebooks/03_Weekly_Results_and_Review.ipynb`](notebooks/03_Weekly_Results_and_Review.ipynb) | Tracking evaluated results and diagnostics |
| [`requirements.txt`](requirements.txt) | Python package versions used in the documented research |
| [`data/README.md`](data/README.md) | Data-access restrictions and reproducibility prerequisites |

**Recommended environment:** Python 3.12 with NumPy, pandas, SciPy, scikit-learn, Matplotlib and JupyterLab. After obtaining the authorised working project, install dependencies with:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

**Reproducibility qualification:** The public notebooks refer to the original working archive's helper code and course-supplied data. Therefore, the public repository **is not a standalone executable reproduction package**. The complete local project retains the original starter arrays, 72 paired portal returns, saved snapshots, technical logs and additional notebooks. It is kept separately because redistribution permissions for some course materials are unconfirmed.

## Limitations, ethics and data access

- **Coverage and bias:** Observations are adaptively concentrated around promising regions; F8 has only 49 observations in eight dimensions.
- **Modelling:** Stationary Matérn kernels may miss narrow peaks, discontinuities and changes in smoothness. GP-UCB is not guaranteed to discover global maxima.
- **Evaluation:** Cross-validation on adaptively sampled points can overstate generalisation, and repeated model tuning creates selection effects.
- **Responsible interpretation:** No personal or demographic data are involved in the benchmark. That does not validate the method for healthcare, lending or other high-stakes uses.
- **Source-data rights:** The original course-provided `.npy` arrays and raw portal histories are not redistributed without confirmed permission. The public documentation does not confer a licence for third-party course content.

See the [datasheet](docs/DATASET_DATASHEET.md), [model card](docs/MODEL_CARD.md), and [public-data notice](PUBLIC_PACKAGE_NOTICE.md) for details. Documentation can be reviewed publicly; no blanket reuse licence for course-provided materials is implied.

## References

- Frazier, P. I. (2018), [*A Tutorial on Bayesian Optimization*](https://arxiv.org/abs/1807.02811).
- Srinivas et al. (2010), [*Gaussian Process Optimization in the Bandit Setting*](https://arxiv.org/abs/0912.3995).
- Rasmussen & Williams (2006), [*Gaussian Processes for Machine Learning*](https://gaussianprocess.org/gpml/).
- Gebru et al. (2021), [*Datasheets for Datasets*](https://arxiv.org/abs/1803.09010).
- Mitchell et al. (2019), [*Model Cards for Model Reporting*](https://arxiv.org/abs/1810.03993).

---

**Project status:** Research observations verified through Round 9 (247 actual pairs). Subsequent unevaluated proposed inputs are intentionally not published as observed results.
