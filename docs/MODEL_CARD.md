# Model Card: Hybrid GP-UCB for Eight-Function Black-Box Optimisation

**Approach:** Hybrid Gaussian Process–Upper Confidence Bound (GP-UCB)  
**Model-card version:** 1.1 · **Dataset cutoff:** Results through **Round 9**, 8 December 2026  
**Implementation status:** Nine rounds evaluated; **Round 10 is only proposed**  
**Developer and maintainer:** Vivek Anand (student researcher; GitHub: `vivek-v-anand`)  
**Codebase:** Python / NumPy / SciPy / scikit-learn with notebook-based research records

> This card follows the **basic details, intended uses, training data, metrics, ethical considerations and distribution** fields supplied in course Mini-lesson 21.2, adapting Mitchell et al. (2019) to a **sequential optimisation system** rather than a deployed classifier. [Dataset provenance and rights](DATASET_DATASHEET.md) are documented separately.

## 1. Model overview

### What is the system?

For each of eight unknown functions, the system selects **one next query point** using the history of prior evaluated inputs and scalar outputs. The objective is **maximisation**, not classification. Seven functions use **independent Gaussian Process surrogate models** plus the Upper Confidence Bound (UCB) acquisition rule:

\[
a_{\mathrm{UCB}}(\mathbf{x})=\mu(\mathbf{x})+\kappa\sigma(\mathbf{x}).
\]

Here, \(\mu\) is the predicted mean, \(\sigma\) the GP conditional predictive standard deviation and \(\kappa\) a function-specific heuristic exploration weight. **F1** is a documented **empirical coordinate-search exception** because its raw-output GP had poor validation performance. The system is best understood as a *human-reviewed, sequential experimental design policy*, not a single fixed neural network or web service.

### Version / maturity

Version 1.1 describes the latest documented GP-UCB configuration, fitted to the **247 actually observed pairs** through Round 9. The later candidate proposals have not been evaluated at this data cutoff. Exact individual submission strings and weekly discussion materials remain in the private research archive rather than in this public documentation repository. The policy has evolved across rounds and is **not frozen or independently benchmarked as a production model**.

## 2. Intended use and exclusions

**Appropriate:** Educational BBO where hidden bounded-input functions can be queried at substantial cost or delay; transparent comparison of sequential acquisition choices; exploration vs exploitation research; surrogate-model diagnostics and documentation of uncertainty-sensitive decisions.

**Not appropriate without redesign:** Autonomous high-stakes decisions, medical or financial deployment, unconstrained/dynamic domains, discrete/categorical optimisation without adapting the candidate generator, problems with severe nonstationarity or abrupt discontinuities, guaranteed global optimisation, or inferring calibrated outcome probabilities from raw UCB scores.

**Users:** Student author, instructors, peers and research collaborators familiar with uncertainty modelling. A new researcher must load the authorised starter data, inspect the exact round cutoff and rerun validation rather than accepting prior outputs as a turnkey production system.

## 3. Model details and training data

**Input:** One function ID, a \(d\)-dimensional vector within the unit box, and a function-specific historical dataset; \(d\) is 2, 2, 3, 4, 4, 5, 6, 8 for F1–F8. **Output:** The **chosen next input vector**, accompanied by surrogate predictions, model SD, UCB components, settings and rationale where applicable. An actual score is produced **only by the external evaluator**, not by GP-UCB itself.

**Training data:** 175 course-supplied initial observations plus 72 actual portal evaluations from nine completed rounds, totalling **247**. The dataset is adaptive, not a random holdout. F1/F2 have 19 observations each and F8 has 49 in eight dimensions. [Full datasheet](DATASET_DATASHEET.md).

**Surrogates:** Separate Matérn GPs with standardised per-function outputs. As of Round 10:

| Function(s) | Query method | Key settings / reasons |
|:--|:--|:--|
| F1 | Empirical local coordinate probe | GP diagnostic only; weak generalisation; no reliable GP forecast asserted |
| F2 | ARD Matérn 5/2 GP-UCB | \(\kappa=2.5\), assumed regularisation \(\alpha=0.04\) |
| F3 | ARD Matérn 5/2 GP-UCB | \(\kappa=2\); exploration retained given weak predictive validation |
| F4 | Shared-length Matérn 5/2 GP-UCB | \(\kappa=1.5\); local search with uncertainty |
| F5 | Shared-length Matérn 5/2 GP-UCB + boundary probes | \(\kappa=1.5\); deliberate controlled experiments near upper corner |
| F6 | Shared-length Matérn 3/2 GP-UCB | \(\kappa=1.5\); revised rougher kernel after forecast miss |
| F7 | Shared-length Matérn 5/2 GP-UCB | \(\kappa=1.5\); refinement near new best |
| F8 | ARD Matérn 5/2 GP-UCB | \(\kappa=2\); retain exploration in eight dimensions |

Unless specified for F2, \(\alpha=0.0025\) is used in other GPs. These alphas are **regularisation/model-noise assumptions**, not identified measurement-noise variances. Kernel amplitudes and lengths are refitted as new data arrive. Candidate search uses roughly **32,768 global Sobol points and 2,048 local points around each of three strong observations** (plus F5 boundary points); this is finite scoring, **not exact continuous acquisition maximisation**. Candidates are formatted, deduplicated and checked before submission.

**Auxiliary diagnostics:** Linear regression, SVM/SVR and small neural networks were used to probe nonlinearities, input sensitivity and classification thresholds; they have **not replaced GP-UCB**. No convolutional network or language model selects the numerical query via trained decoding settings.

## 4. Development across ten rounds

| Round | Main documented decision and learning |
|:--|:--|
| 1 | Build the first GPs; general GP-UCB with \(\kappa=2\); empirical F1 exception |
| 2 | Incorporate returned outcomes; expand Sobol/local candidate pools and exploration for selected functions |
| 3 | Validation supports ARD length scales for F2/F8; continue per-function acquisition choices |
| 4 | Refine F1 local probing; use regression, SVM and neural models for diagnostics |
| 5 | Evaluate NN depth/width vs GP; inspect candidate boundaries for F5 |
| 6 | Strengthen F2 regularisation after a large forecast miss; test inward F5 boundary perturbation |
| 7 | Repeated cross-validation checks; revise exploration weights and inspect overfitting |
| 8 | Introduce ARD for F3/F6 at that stage; stricter prompt-evidence and portal-format checks |
| 9 | Examine candidate-search budget; revise F6 to a shared-length Matérn 3/2 GP |
| **10 proposed** | Refit on Round 9 actual results, audit transparency/sampling gaps, and generate new queries; **no Round 10 results yet** |

The evolution does not constitute controlled causal evidence that each change caused an improvement. Model choices were often adapted after observing previous outcomes and may be subject to selection bias.

## 5. Quantitative performance

**Primary optimisation metric:** Best **actual observed** score per function through Round 9, and changes from that function's initial best. Cross-function raw scores are not combined because scales differ. **Secondary diagnostics:** Function-specific cross-validation normalised RMSE (NRMSE), training error, rank diagnostics, and **saved one-step-ahead actual-minus-forecast errors** expressed in model-SD units. A lower NRMSE is better; diagnostic values are not guarantees on future adaptively selected candidates.

| Function | d | Starter n | Total actual n | Initial best | Best actual after Round 9 | GP CV NRMSE* |
|:--|--:|--:|--:|--:|--:|--:|
| F1 | 2 | 10 | 19 | 7.71088e-16 | 3.61667e-05 | 0.7891 |
| F2 | 2 | 10 | 19 | 0.611205 | 0.741317 | 0.5413 |
| F3 | 3 | 15 | 24 | -0.0348353 | -0.0174818 | 0.9015 |
| F4 | 4 | 30 | 39 | -4.02554 | 0.591711 | 0.1372 |
| F5 | 4 | 20 | 29 | 1,088.86 | 8,662.41 | 0.1026 |
| F6 | 5 | 20 | 29 | -0.714265 | -0.0718258 | 0.4384 |
| F7 | 6 | 30 | 39 | 1.36497 | 2.48439 | 0.3505 |
| F8 | 8 | 40 | 49 | 9.59848 | 9.90164 | 0.1847 |

\* Selected GP model diagnostics as recorded in the Round 10 analysis. **F1's GP is not used for selection**. The eight outputs have different numerical units and signs; **percentage improvements from near-zero or negative initial values can be misleading**. No true global maxima are known.

*The best-observed scores are tabulated above. The original chart is retained in the private project archive.*

*Best-so-far on actual evaluations only. Round 0 is the starter sample; Round 10 proposals have no returned scores.*

**What worked:** Every function exceeded its initial observed best during the nine completed rounds. The strongest absolute/relative examples include F5's move from approximately 1,089 to 8,662 and F7's latest new best of 2.484386. In the most recent completed round (Round 9), **F1 and F7** improved their best observed scores; the other six added observations without new maxima.

**Failure modes visible in results:** A previous F6 result was about **4.91 model SD** below the saved mean forecast; another F2 result missed by about **11.8 model SD**. F6's later Round 9 error was smaller (about −0.83 SD) but a single better prediction does **not** validate posterior calibration. F3 has a large gap between its training NRMSE (0.0094) and validation NRMSE (0.9015), illustrating overfitting/misspecification risk. A successful UCB query does not validate the numerical posterior forecast.

**Evaluation limits:** Validation folds are taken from **adaptively sampled observations**, and repeated model selection can bias reported CV scores. There is no independent, uniformly sampled out-of-domain test suite and no formal global-optimum benchmark. The results should be interpreted as educational experiment history rather than proof of general optimisation superiority.

## 6. Assumptions and limitations

1. **Kernel locality/stationarity.** Nearby points are assumed to carry useful information. Narrow peaks, irregular discontinuities, nonstationary smoothness and intricate high-dimensional interactions may violate the Matérn approximation.
2. **Conditional uncertainty can be miscalibrated.** GP posterior SD depends on fitted kernel/noise assumptions and omits some model uncertainty. The heuristic UCB \(\kappa\) does not confer an automatic probabilistic coverage guarantee.
3. **Sparse/high-dimensional evidence.** F8 has 49 observations in eight dimensions; Sobol candidate coverage does not equal observed coverage.
4. **Adaptive sampling bias.** F1 points cluster locally and F5 probes the upper corner; ordinary cross-validation may be overly reassuring in those regions.
5. **Data/portal limits.** Only one actual evaluation per function per round; delayed feedback; hidden function definitions and possible output noise are unknown; coordinates are restricted to six decimals below 1.
6. **Manual decisions.** F1's empirical override and function-specific tuning improve practical flexibility but create operator-dependent choices requiring documented rationales.
7. **No proof of optimum or causal attribution.** The observed best is a sample incumbent; comparisons to surrogate alternatives are exploratory and confounded by changing data histories.

## 7. Ethical considerations, accountability and interpretation

No persons or sensitive demographic attributes are modelled, so individual-level fairness metrics and subgroup accuracy comparisons are **not applicable** to the dataset as presently defined. This is not an evaluation of demographic fairness, and the absence of sensitive fields does not establish fairness in future real-world deployments. The relevant ethical risks are instead **overclaiming scientific certainty, leaking course-provided materials without permission, hiding negative experiments, reporting predictions as results, and misrepresenting reproducibility or ownership**.

Mitigations include immutable observed-history files, pre-submission proposal snapshots, retained contrary outcomes, strict query-format checks, dependency versions, documentation of AI-assisted drafting and explicit separation of **tested outcomes**, **model scores** and **future proposals**. The datasheet identifies unknown redistribution rights; publication of original course materials should be reviewed against course terms. Users should avoid presenting this optimiser as validated for high-stakes real-world decisions.

## 8. Distribution, licensing and access

**Public documentation repository:** https://github.com/vivek-v-anand/bbocapstone. Public accessibility and the documentation files were verified after this model-card data cutoff. The public repository includes selected source notebooks with their execution outputs cleared, the model card, datasheet, aggregate outcomes and environment information. The private course-supplied starter dataset, raw portal results and shared local helper modules are not redistributed. Model weights are **refitted each round**; there is no separately distributed, immutable trained-model binary. The project does **not assert a blanket permissive licence** for course material or an unspecified licence for the code. Verify rights and repository licence before reuse.

**Contacts and feedback:** Issues or contributions may be raised through the above repository once it is public. The author maintains the project history and documentation.

## 9. Reporting sufficiency and improvements

This card answers the requested overview, intended use, ten-round history, metrics, assumptions and ethical questions. More detail is useful **where it is auditable**, not merely longer. Future releases should add an independently held-out prospective test, prospective interval-coverage audit, decision sensitivity to \(\kappa\)/kernels, model/data version identifiers, dates of confirmed submission, and explicit dataset licensing clearance if obtained. Updating these measures when outcomes arrive improves clarity and usefulness.

## References and related records

- Mitchell et al. (2019), [Model Cards for Model Reporting](https://research.google/pubs/model-cards-for-model-reporting/).
- Srinivas et al., [Gaussian Process Optimization in the Bandit Setting](https://arxiv.org/abs/0912.3995).
- Frazier, [A Tutorial on Bayesian Optimization](https://arxiv.org/abs/1807.02811).
- [Dataset datasheet](DATASET_DATASHEET.md); [project README](../README.md); more detailed numerical decision records and transparency notes are retained in the private research archive.