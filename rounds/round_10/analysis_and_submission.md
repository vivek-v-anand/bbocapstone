# Round 10 — analysis, queries and reflection

**Vivek Anand · 8 December 2026**

## What was updated

All 72 cumulative input–output pairs match the saved submissions. The 64 earlier
outputs are unchanged; only the eight Round 9 results were appended. The project
now holds **247 actual observations**: 175 starter pairs and 72 weekly returns.
Counts for F1–F8 are **19, 19, 24, 39, 29, 29, 39 and 49**.

The supplied Windows path is not directly accessible. This update used the saved
master project package and the two uploaded text files. Personal changes made only
in the Windows folder are not included automatically. Eleven prior active notebooks
were archived before the update; old decisions, training snapshots and reflections
remain intact. Exact submission dates remain unknown.

**Round 10 is prepared, not confirmed submitted. Its actual outputs are unknown.**

## Round 9 actual performance

| Function | Round 9 output | Previous best | Best now | Result |
|---|---|---|---|---|
| 1 | 3.616673862e-05 | 2.377402583e-05 | 3.616673862e-05 | New best |
| 2 | -0.1482719638 | 0.7413168853 | 0.7413168853 | No new best |
| 3 | -0.04808808732 | -0.01748176085 | -0.01748176085 | No new best |
| 4 | 0.3951624386 | 0.5917108157 | 0.5917108157 | No new best |
| 5 | 7786.300466 | 8662.405001 | 8662.405001 | No new best |
| 6 | -0.1723296208 | -0.07182584837 | -0.07182584837 | No new best |
| 7 | 2.484385526 | 2.439575911 | 2.484385526 | New best |
| 8 | 9.782532885 | 9.901640736 | 9.901640736 | No new best |


F1 improves its previous best by **52.13%**; F7 improves by
**1.84%**. These are per-function comparisons, not a combined
score. The other six queries did not set new bests; their responses still add evidence.

F6 returned −0.172329621, below its best of −0.0718258484. Its forecast was
−0.113536866 with model SD 0.071013764: error −0.8279 model SD. That is smaller
than the −4.9103 diagnostic ratio in Round 8. One better forecast does not prove
calibration or that the model change alone caused the improvement.

F5 returned **7786.300466047766** for its x2 −0.05 probe, exactly matching the
earlier x3 and x4 −0.05 probes. All original digits are retained. The equality is
compatible with local symmetry, but does not prove a hidden formula or a data error.
Its best remains **8662.405001248297** at the legal upper corner.

## Part 1 — exact Round 10 query strings

Copy only the string into the corresponding function's portal field. All values
start with 0 and have six decimals; none repeats an observed input.

| Function | Query |
|---|---|
| 1 | `0.675399-0.686895` |
| 2 | `0.694787-0.006520` |
| 3 | `0.115448-0.009381-0.565161` |
| 4 | `0.383925-0.394411-0.405212-0.429239` |
| 5 | `0.999999-0.999999-0.999999-0.899999` |
| 6 | `0.497414-0.441798-0.691743-0.728665-0.129085` |
| 7 | `0.005300-0.128425-0.266346-0.426322-0.288706-0.690485` |
| 8 | `0.004230-0.365135-0.170483-0.010206-0.960999-0.516374-0.117130-0.033193` |


## Why these queries

The selected model families, regularisation levels and exploration weights remain
as reviewed in Round 9. Amplitudes and length scales are refitted on the new data.
Independent Matérn GPs use separate lengths for F2/F3/F8, shared lengths otherwise,
and smoothness 5/2 except F6 at 3/2. F1 is an empirical exception.

For F2–F8, the score is **predicted mean + kappa × conditional model SD**. The
candidate pool combines 32,768 global Sobol inputs with 2,048 near each of the
three best observations; F5 adds boundary/coordinate probes. Candidate scoring
does not consume portal evaluations. Inputs are rounded before scoring and checked
for novelty. The F5 minimum distance is 0.05; other queries must exceed 1e-5.

| Function | Evidence and reasoning |
|---|---|
| 1 | Hold x1=0.675399 and reduce x2 from 0.689395 to 0.686895. Two preceding −0.0025 steps improved the observed best. This is local evidence; no monotonicity or reliable GP forecast is claimed. |
| 2 | The latest x1=0.241541 exploration returned −0.148272. The refitted GP selects x1 near 0.695 and x2 near zero, close to the best observed region. Although drawn from the global pool, this query is geographically local (nearest distance 0.00429). Kappa remains 2.5. |
| 3 | The latest output −0.0480881 did not beat −0.0174818. Retain kappa=2 and ARD while testing a different low-x2 region. Validation remains weak; the positive UCB score is not a prediction of a positive actual output. |
| 4 | The last two local trials did not beat the Round 7 best. The current shared GP selects another nearby combination with kappa=1.5. Its mean is below the best; the uncertainty bonus gives the query its exploratory value. |
| 5 | GP-UCB selects x4=0.899999 with the other coordinates at 0.999999. This is a further inward step along x4, now 0.10 below the best corner. Round 6 already tested the same 0.10 change in x2 and returned 7073.380170, giving a matched comparison. The new response is unknown; x1 still lacks a matched 0.05 probe. |
| 6 | Retain the revised shared Matérn 3/2 model and kappa=1.5. Its smaller latest forecast error and current diagnostic support continuity. The new point lies near the Round 7 best, changing the input combination without assuming success. |
| 7 | Two consecutive new bests justify another query near the latest successful region. Kappa=1.5 preserves an uncertainty contribution. The forecast is below the best, so improvement is possible rather than assured. |
| 8 | The latest output 9.782533 is below the best 9.901641. Retain ARD and kappa=2; search finds a different combination near the strong Round 6 observation. With only 49 observations in eight dimensions, many interactions remain unexplored. |


### Model predictions and exploration contribution

Values below use each function's raw units. A UCB score is an optimistic selection
score, **not** an expected output or a guaranteed confidence limit. Model SD is
conditional on the fitted kernel and parameters; it does not include all model
uncertainty or extra noise in a new portal measurement.

| Function | Mean | Model SD | Kappa | Uncertainty bonus | UCB score |
|---|---|---|---|---|---|
| 1 | — | — | — | — | — |
| 2 | 0.6521405423 | 0.02996930433 | 2.5 | 0.07492326084 | 0.7270638031 |
| 3 | -0.02439739542 | 0.04045780504 | 2 | 0.08091561007 | 0.05651821465 |
| 4 | 0.39511504 | 0.1857796056 | 1.5 | 0.2786694085 | 0.6737844485 |
| 5 | 7526.748624 | 198.7824039 | 1.5 | 298.1736059 | 7824.92223 |
| 6 | -0.1388825605 | 0.07326496857 | 1.5 | 0.1098974528 | -0.02898510767 |
| 7 | 2.406655176 | 0.1322514438 | 1.5 | 0.1983771657 | 2.605032342 |
| 8 | 9.861730043 | 0.08409034874 | 2 | 0.1681806975 | 10.02991074 |


F1 has no trusted forecast. For F2 and F5 even the selected UCB score is below
the existing best. The policy chooses the highest score among legal novel
candidates, so these queries should not be described as predicted improvements.
F5 is especially an information-seeking probe around a strong incumbent.

## Diagnostics, assumptions and limitations

Five-fold validation refits output scaling and GP parameters inside every training
fold. ARD checks for F2/F3/F8 repeat three partitions. These are diagnostics on
adaptive observations, not an independent test of accuracy throughout the domain.

| Function | Selected-model CV NRMSE | Training NRMSE |
|---|---|---|
| 1 | 0.7891 | 0.0211 |
| 2 | 0.5413 | 0.1105 |
| 3 | 0.9015 | 0.0094 |
| 4 | 0.1372 | 0.0129 |
| 5 | 0.1026 | 0.0355 |
| 6 | 0.4384 | 0.0107 |
| 7 | 0.3505 | 0.0051 |
| 8 | 0.1847 | 0.0129 |

| Function | Shared mean CV NRMSE | ARD mean CV NRMSE |
|---|---|---|
| 2 | 0.9090 | 0.5641 |
| 3 | 1.0495 | 0.8630 |
| 8 | 0.2007 | 0.1532 |


F3's very low training error and much larger validation error illustrate the
danger of trusting apparent fit. F1's raw-scale error is dominated by a large
negative response relative to its tiny positives, so its GP is diagnostic only.
Bound warnings for selected ARD lengths are retained; no feature is declared irrelevant.

Matérn similarity assumes useful local smoothness and a stationary relationship
between distance and correlation. Narrow peaks, changing smoothness or unknown
noise may violate these assumptions. Alpha values (0.04 for F2, 0.0025 elsewhere)
are regularisation assumptions, not measurements of actual function noise.

Sampling is adaptive and clustered. All nine weekly F1 inputs fall in a small
neighbourhood, and F5 increasingly concentrates near the upper corner. A large
Sobol candidate pool does not remedy sparse actual observations. Notebook 12
reports per-coordinate ranges, boundary concentration and distances from a fixed
4,096-point reference sample to the data. These summaries do not prove joint
coverage or known-optimum convergence. The principal limitation remains potentially
overconfident surrogate uncertainty in poorly observed regions.

## Transparency and reproducibility

- Notebook 02 contains the numerical method, settings and exact selection rule.
- Notebook 12 records the decision log, score components, controlled probes,
  coverage diagnostics, provenance and strict final-query checks.
- `proposal.json` and `training_data.json` preserve each pre-outcome decision.
- Actual results, raw exports and hashes remain separate from predictions.
- Fixed seeds, package versions, original arrays and archived notebooks support
  repetition. Floating-point variation across systems remains possible.
- Twelve notebooks and 91 code cells executed successfully. Thirteen history
  tests and thirteen deliberate query-format cases passed.

The numerical dependencies match the pinned versions; this run used Python
3.12.16. Historical numerical decisions and their original runtime records are
preserved. The [chart gallery](figures/README.md),
[decision log](tables/decision_log.csv) and
[transparency audit](tables/transparency_audit.json) provide supporting evidence.

## Part 2 — discussion reflection

The following draft is **586 words including the five questions**, within the
700-word limit. It describes the prepared proposal. Post it after making your
own portal submission.

**1. What reasoning guided your submission for this tenth round? Explain your strategy. How did patterns from the previous rounds influence your decisions for each function?**

My Round 10 proposal retains a mixture of exploration and exploitation, with decisions tailored to each function. I refitted the models using the latest actual results while retaining the reviewed model settings.

- **F1:** Two improving decreases in x2 support another small step of −0.0025, holding x1 fixed.
- **F2:** The latest exploratory result was negative, so the updated model returns near the strongest observed region.
- **F3:** Prediction remains difficult; I retain exploration and test a different region.
- **F4:** Recent local trials did not beat the best, so I test another nearby combination with uncertainty included.
- **F5:** Three matched inward probes returned 7786.300466. The next probe lowers x4 by 0.10, allowing comparison with an earlier x2 probe of the same size.
- **F6:** The revised model predicted the latest outcome more closely; I retain it and explore a nearby combination.
- **F7:** A second consecutive improvement supports refinement near the new best.
- **F8:** Recent results remain below the best, so I retain uncertainty when testing another combination.

**2. How transparent is your decision-making process? If another researcher reviewed your notes and data, could they follow your logic and reproduce your strategy? What information would they need to fully understand your approach?**

The process is traceable through the Python notebooks, original data, actual submissions, training snapshots and decision log. I record the objective, kernel, regularisation, exploration weight, candidate construction, random seeds and package versions. For F2–F8, the log separates predicted performance from the uncertainty bonus in GP-UCB. F1's empirical exception is explicit. Reproduction requires the complete project and its dependencies; predictions and unknown outcomes remain separate from observations.

**3. What assumptions are you making in your search/optimisation strategy? Identify at least one key assumption related to the functions or the optimisation process. How might this assumption shape or limit your results?**

The Gaussian processes assume that nearby inputs contain useful information about one another, represented by a stationary Matérn kernel. Sharp transitions or narrow peaks could violate this approximation. Regularisation is also an assumed noise allowance, not a measured noise level. These choices shape both predictions and uncertainty, potentially overlooking valuable regions. F1's local trend and F5's equal responses are evidence to investigate, not established global rules.

**4. Where do you see gaps or potential biases in your data set? Consider the distribution of your queries, unexplored areas or patterns in how you sampled the search space.**

Successful observations attract subsequent queries, creating uneven coverage. F1's weekly inputs cluster in a small region; F5 concentrates near the upper corner. Higher-dimensional interactions remain sparsely observed: F8 has only 49 observations across eight inputs. Global candidate generation helps consider alternatives but does not supply new evidence until a point is evaluated. I document these gaps rather than treating dense candidate scoring as dense observed coverage.

**5. What is one significant limitation of your approach? Consider factors such as computational constraints, sampling biases or assumptions about function behaviour that might affect the validity or generalisability of your results.**

The main limitation is that surrogate uncertainty can underestimate actual model error. Limited, adaptively collected observations cannot establish global accuracy, and cross-validation may favour the regions already sampled. F6's earlier forecast miss illustrates this risk, despite its better latest prediction. I therefore retain exploration, compare saved forecasts with actual returns and avoid claiming that the best observed point is the global optimum.


## Download and weekly maintenance

The complete project ZIP contains the original data, all prior decisions, twelve
executed notebooks, Python exports, charts and updated documentation. Three
smaller independent ZIPs reconstruct the same project when extracted into one
new parent directory. They share the `BBO_Challenge` root and have no overlapping
file entries. Keep the previous local folder as a backup and carry across any
personal notes not present in the saved master.

Next: submit one exact query per function, post the reflection under your own
discussion entry, and retain the returned outputs. Record the actual submission
date if known. No portal, forum or GitHub publishing has been performed here.