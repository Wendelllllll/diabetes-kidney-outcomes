# Kidney function after starting diabetes medication

**UC San Diego · MED 264 · All of Us Research Program**

Our team studied adults with type 2 diabetes who started an SGLT2 inhibitor (SGLT2i) or a GLP-1 receptor agonist (GLP-1RA). I was responsible for both statistical analyses in the final report. Each answers a different question about estimated glomerular filtration rate (eGFR).

| Question | My analysis | What it uses |
| --- | --- | --- |
| How soon did eGFR decline by 20% or 40%? | Cox proportional hazards models | Time to each threshold within two years of treatment initiation |
| How did eGFR change across visits? | Linear mixed-effects model with treatment-by-time interactions | Repeated measurements, with a random intercept for each patient |

I used SQL and Python to prepare longitudinal records, align laboratory measurements to drug exposure and calculate change from baseline. The [available Python notebook](notebooks/02_longitudinal_mixed_effects.ipynb) shows an earlier model with a shared time slope. The [analysis notes](docs/analysis-notes.md) distinguish that version from my final models.

## Who entered the analysis?

The final report describes **1,197 patients**, including 803 in the GLP-1RA group and 394 in the SGLT2i group. We excluded patients recorded as receiving both classes. The survival section reports **1,141 patients** for the 20% endpoint. The report does not fully explain the difference, so the overall count should not be used as the sample size for every model.

We linked demographic, medication, laboratory and diagnosis records. The report includes Kaplan–Meier curves and cumulative hazard plots alongside the Cox models. The longitudinal model adjusted for demographics and comorbidities and used pre-treatment observations as its reference.

## Reported results

The final report gives the following treatment comparisons, with GLP-1RA as the reference:

| Endpoint | Hazard ratio for SGLT2i | 95% confidence interval | p-value |
| --- | --- | --- | --- |
| 20% decline in eGFR | 1.44 | 0.98–2.11 | 0.0612 |
| 40% decline in eGFR | 1.92 | 0.89–4.13 | 0.0976 |

Neither comparison met the study's 0.05 significance threshold. This does not establish equivalence between treatments.

The longitudinal model reported a more negative treatment-by-time coefficient for SGLT2i. A direct statistical comparison between the two slopes is not provided in the report. Time was standardized, so these coefficients should not be described as annual rates of decline.

These are results recorded in the final report, not results regenerated from this repository. The study is observational; treatment selection, missing prescription records, and uneven follow-up limit causal interpretation.

## What is in this repository

The available notebooks are earlier local versions. They cover data preparation and exploratory regression, but do not reproduce every analysis in the final report.

| File | Contents |
| --- | --- |
| [Cohort and regression notebook](notebooks/01_cohort_and_regression.ipynb) | SQL extraction, cohort preparation, linear and logistic regressions |
| [Mixed-effects notebook](notebooks/02_longitudinal_mixed_effects.ipynb) | Earlier random-intercept model with a shared time slope |
| [Analysis notes](docs/analysis-notes.md) | Differences between the report and available code, corrections, and open checks |
| [Synthetic demo](scripts/synthetic_demo.py) | Small example using entirely artificial data |
| [Notebook checker](scripts/check_notebooks.py) | Source syntax and saved-output checks |

The final report names `survival.ipynb` in the All of Us workspace as the survival-analysis source. That file and the final mixed-effects implementation have not yet been recovered. The model in the current mixed-effects notebook has no treatment-by-time interaction.

**Tools used in the study:** SQL/BigQuery, Python, pandas, NumPy, statsmodels, and R's survival and survminer packages. The R survival code is not included here.

## Running the code

The research notebooks require an authorized All of Us Researcher Workbench with access to Registered Tier v7. Queries read the `WORKSPACE_CDR` environment variable. Review [requirements.txt](requirements.txt) against that environment before running either notebook from the beginning. Dependency ranges are not a verified lockfile.

For a local demonstration without participant data:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "numpy>=1.24,<3" "pandas>=2.0,<3" "statsmodels>=0.14,<0.15"
python scripts/synthetic_demo.py
```

The demo generates artificial repeated measurements and fits a random-intercept model with a treatment-by-time interaction. It illustrates the model structure; it does not reproduce the study's data, estimates, or full adjustment set.

## Data and validation

Participant data, individual trajectories, and saved research outputs are excluded. The full report is not reproduced here because its tables and figures need a separate disclosure review.

Notebook source checks run through GitHub Actions and can also be run with `python scripts/check_notebooks.py`. The synthetic demo has run successfully. The research notebooks have not been rerun after repository edits, and source checks do not validate the clinical analysis.

Clear outputs before sharing executed notebooks and follow the All of Us [Data and Statistics Dissemination Policy](https://www.researchallofus.org/faq/data-and-statistics-dissemination-policy/).
