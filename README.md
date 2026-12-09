# Black-Box Optimisation (BBO) Capstone

**Vivek Anand | Imperial College / Emeritus AI & ML course**

## Module 21 — Responsible ML documentation

These are the two documents required for the Module 21 submission:

- **[Dataset datasheet](docs/DATASET_DATASHEET.md)** — motivation, composition, data collection, preprocessing, uses, distribution, rights and maintenance.
- **[Model card: Hybrid GP-UCB](docs/MODEL_CARD.md)** — model overview, intended use, evolution, results, evaluation, limitations and ethical considerations.

They follow the course's **Mini-lessons 21.1 and 21.2**.

## Project overview

The BBO challenge involves maximising **eight separate unknown numerical functions**, using only one evaluation per function per round. The primary approach is Gaussian Process Upper Confidence Bound (GP-UCB), selecting candidates using a predicted mean and an uncertainty bonus. **Function 1** is an explicitly documented empirical local-search exception because its GP has poor validation performance.

**Verified dataset cutoff:** 247 actual input/output pairs = 175 starter observations + 72 actual portal evaluations from nine completed rounds. The proposed Round 10 queries are **not** included as actual observations.

| Function | Dimension | Actual observations | Best observed result through Round 9 |
|---|---:|---:|---:|
| F1 | 2 | 19 | 0.0000361667 |
| F2 | 2 | 19 | 0.7413169 |
| F3 | 3 | 24 | -0.0174818 |
| F4 | 4 | 39 | 0.5917108 |
| F5 | 4 | 29 | 8662.4050 |
| F6 | 5 | 29 | -0.0718258 |
| F7 | 6 | 39 | 2.4843855 |
| F8 | 8 | 49 | 9.9016407 |

The output scales differ: raw results must not be added across functions, and best *observed* values are not established global maxima.

## Round 10 methodology and reflections

- [Analysis, model diagnostics and function-by-function query reasoning](rounds/round_10/analysis_and_submission.md)
- [Proposed Round 10 query strings](rounds/round_10/submission_strings.txt)
- [Round 10 reflection: transparency and interpretability](rounds/round_10/reflection.md)

The optimisation uses independent Matérn GPs, function-specific regularisation and exploration weights, global Sobol candidate search and local sampling around promising observations. Kernel assumptions, sparse high-dimensional coverage, adaptive selection bias and prospective prediction errors are documented in the model card.

## Published code and notebooks

A selection of the core Python/Jupyter research notebooks is available for review. Saved execution outputs have been removed from this public release:

- [01 — Data exploration](notebooks/01_Data_Exploration.ipynb)
- [02 — Hybrid Bayesian optimisation](notebooks/02_Hybrid_Bayesian_Optimisation.ipynb)
- [03 — Weekly results and review](notebooks/03_Weekly_Results_and_Review.ipynb)
- [12 — Transparency and Round 10 review](notebooks/12_Transparency_and_Round_10_Review.ipynb)

The [Python package requirements](requirements.txt) and [project configuration](project_config.json) are also included. The notebooks refer to a local working project's helper module and authorised raw datasets, which are not included in this public release. They should be read as documented source examples, **not as immediately executable standalone notebooks**.

## Data availability and responsible release

The original course starter arrays, raw portal histories and some original working material are **not included in this public documentation release** because unrestricted permission to redistribute the course-provided files has not been verified. Reproduction of the full numeric workflow requires the authorised starter data and actual evaluator outputs. This public repository shares the required documentation and research decision record, **not a complete executable copy of the private working archive**. See [public-release notice](PUBLIC_PACKAGE_NOTICE.md) and the [datasheet](docs/DATASET_DATASHEET.md).

## Course submission URL

**https://github.com/vivek-v-anand/bbocapstone**
