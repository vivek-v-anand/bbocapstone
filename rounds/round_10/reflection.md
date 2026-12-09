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