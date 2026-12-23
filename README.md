# DLM_for_PD

# Causal Effects of Vaccination, Education and Health Expenditure on Life Expectancy

**Comparing Double Machine Learning procedures for panel data with fixed effects.**

We apply and compare the panel DML procedures of Clarke & Polselli (2026) on the WHO Life Expectancy dataset, and
validate the estimator configurations on semi-synthetic data with a known effect.

---

## 1. Research question

Does reaching ≥90% polio vaccination coverage, additional schooling, or a larger
health share of government expenditure causally raise life expectancy, once
unobserved time-invariant country heterogeneity is accounted for?

Because the true effect is unknown in observational data, a single estimate cannot
be trusted. We therefore compare **3 fixed-effects procedures × 3 nuisance learners**
and use semi-synthetic experiments (known θ₀ = 0.5 on the *real* covariates) to decide
which configurations are credible.

| Component | Options |
|---|---|
| Treatment | `Polio ≥ 90%` (binary), `Schooling` (years), `Total expenditure` (pp of budget) |
| Fixed-effects procedure | `cre`, `fd-exact`, `wg-approx` |
| Nuisance learner | LASSO (polynomial dictionary), Random Forest, XGBoost |
| Outcome | Life expectancy (years) |
| Score / cross-fitting | Neyman-orthogonal partialling-out (`orth-PO`), 5-fold **block** cross-fitting by country |
| Inference | Cluster-robust SE at country level |

---

## 2. Data

### Source

**WHO Life Expectancy dataset** (Kaggle mirror of WHO Global Health Observatory +
World Bank indicators):

- https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who

### Columns used

| Role | Columns |
|---|---|
| Unit / time | `Country`, `Year` |
| Outcome | `Life expectancy ` (note trailing space in the raw header) |
| Treatments | `Polio`, `Schooling`, `Total expenditure` |
| Covariates | `GDP`, `Alcohol`, ` HIV/AIDS`, `Schooling` or `Total expenditure` (whichever is not the treatment) |
| Excluded | `Population`, `Adult Mortality`, `infant deaths`, `under-five deaths`, ` BMI `, `thinness*`, `Measles`, `Hepatitis B`, `Diphtheria`, `percentage expenditure`, `Income composition of resources`, `Status` |

**Why excluded.** Mortality / thinness / BMI are components or mediators of the
outcome ("bad controls"); immunisation columns are mediators; `percentage expenditure`
is mechanically `GDP × Total expenditure / 100`; `Income composition of resources`
overlaps with schooling; `Status` is time-invariant and absorbed by fixed effects.
`Population` is dropped because digit-drop corruption affects almost every country
and it is a weak confounder once country effects are removed.
---

## 3. Requirements

### R and packages

- **R ≥ 4.1** (the `xtdml` package itself requires ≥ 3.5, but `mlr3 ≥ 1.3.0` and
  `mlr3tuning ≥ 1.5.0` pull in newer R).
- No GPU required. Everything runs on a laptop CPU.

```r
install.packages(c(
  # data handling / baselines
  "data.table", "zoo", "fixest", "sandwich",
  # DML stack
  "xtdml",            # >= 0.1.13 (CRAN); dev: remotes::install_github("POLSEAN/xtdml")
  "mlr3", "mlr3learners", "mlr3tuning", "paradox", "bbotk", "lgr",
  # base learners
  "glmnet", "ranger", "xgboost"
))
```

`xtdml` imports `DoubleML`, `R6`, `mlr3misc`, `checkmate` and others; they are
installed automatically. Tested with `xtdml 0.1.13`, `mlr3 1.3.x`, `mlr3tuning 1.5.x`,
`bbotk 1.8.x`.
