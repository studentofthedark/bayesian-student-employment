# Student employment patterns in Finland, 2019–2024

Bayesian Data Analysis course project examining employment by education level, sex, year and region using four binomial and beta-binomial regression models.

## Data

Source: [Statistics Finland, StatFin table 13g2](https://pxdata.stat.fi/PxWeb/pxweb/en/StatFin/StatFin__tyokay/13g2.px/), Employment of students by level of education, field of education, sex and region of residence, 2019–2024. The supplied Excel extract contains the selected categories; preprocessing yields 1,368 aggregated observations. The extract is a subset of the original table. Source: Statistics Finland. Open statistical data are generally licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [terms of use](https://stat.fi/en/about-us/get-to-know-statistics-finland/legislation/terms-of-use).

## Requirements

R, Jupyter with IRkernel, and a working Stan C++ toolchain for brms (e.g. Rtools on Windows). Install the R packages as needed:

```r
install.packages(c("IRkernel", "readxl", "dplyr", "tidyr", "ggplot2",
                   "brms", "posterior", "loo", "bayesplot", "scales", "tibble"))
IRkernel::installspec()
```

## Reproduce the analysis

1. Open Jupyter from the repository root and select the R kernel.
2. Run `model_fitting_and_sensitivity.ipynb` from top to bottom. This fits four original models (including the extended Model 2 fit) and four sensitivity models. Fitting can take considerable time. For a fresh run, use an empty `models/` directory.
3. Run `analysis.ipynb` from top to bottom. It loads the saved fits and generates exploratory analysis, diagnostics, posterior predictive checks, PSIS-LOO comparisons, sensitivity summaries and posterior estimates.
4. Generated figures and CSV tables appear in `figures/` and `results/`. 

Fixed seeds are used in the original workflow. Numerical results may vary with R, Stan and package versions. 

## Interpretation notes

The binomial models have problematic Pareto-k diagnostics. Model 4 uses a manually computed beta-binomial log likelihood and the original matrix-based PSIS-LOO procedure (without explicit relative effective sample size adjustment). The original comparison is retained for consistency with the report. The results describe associations, not causal effects. Predictions average regions and years equally, not by student population.

## AI assistance

ChatGPT (OpenAI) was used to support model development, coding and debugging, statistical discussion, interpretation, literature identification, report review and refinement, and repository cleanup. The author is responsible for the analysis and final submission.
