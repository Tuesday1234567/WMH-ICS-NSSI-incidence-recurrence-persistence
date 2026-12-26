# Incidence, recurrence, and persistence of nonsuicidal self-injury among university students: Findings from the World Mental Health International College Student Initiative: main analysis

`main_analysis.Rmd` contains the main regression analyses for the incidence, recurrence, and persistence of nonsuicidal self-injury (NSSI) during 12-month follow-up.

The script omits data import and cleaning, local paths, and table and spreadsheet generation. It retains the original eligibility criteria, model formulas, survey design, pooling across imputations, and multiple-testing procedures.

## Analysis overview

1. Within each imputation, select the baseline group for incidence (`T0_LT_NSSI == 0` and `T0_NSSI_12M == 0`), recurrence (`T0_LT_NSSI == 1` and `T0_NSSI_12M == 0`), or persistence (`T0_LT_NSSI == 1` and `T0_NSSI_12M == 1`).
2. Fit survey-weighted generalized linear models for `T1_NSSI_12M` using `quasipoisson(link = "log")`.
3. Specify university clusters (`ids = ~strata`), country strata (`strata = ~country`), and follow-up weights (`weights = ~followup1_norm_weight`). Set `nest = TRUE` and `survey.lonely.psu = "adjust"`.
4. Use Rubin’s rules to pool log risk ratios and their covariance matrices across 30 imputations. Exponentiate the pooled estimates and confidence limits to obtain risk ratios and 95% confidence intervals. The analysis uses Rubin’s original degrees of freedom and rounds pooled p-values to four decimal places before BH correction.
5. Apply the Benjamini–Hochberg (BH) procedure separately for each outcome in each of the three tables.

All models include COVID-19 period, assessment timing, and country. Recurrence and persistence models also include standardized age at first NSSI onset. The four sociodemographic predictors enter separately in Table 3 and jointly in Tables 4 and 5. Table 5 also includes baseline mental disorder count as a categorical predictor, with zero disorders as the reference.

## tested models and code objects

| Analysis | Code object | Predictors in addition to the common controls |
| --- | --- | --- |
| Minimally adjusted models (Table 3) | `table3_models[[course]][[predictor]]` | One sociodemographic predictor per model |
| Multivariable sociodemographic models (Table 4) | `table4_models[[course]]` | Four sociodemographic predictors |
| Multivariable models adjusted for mental disorder count (Table 5) | `table5_models[[course]]` | Four sociodemographic predictors and categorical disorder count (`md_cat`) |

## Multiple-testing correction

The correction excludes the coefficients for COVID-19 period, assessment timing, country, and age at first NSSI onset. For each outcome, Tables 3 and 4 each include four tests covering female sex, sexual or gender minority status, parental college education, and standardized baseline age. Table 5 includes these four tests and three disorder-count contrasts (1, 2, and 3+ vs 0), for seven tests per outcome.

