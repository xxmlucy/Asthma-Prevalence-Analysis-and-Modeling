<div align="center">

# Asthma Prevalence Analysis and Modeling

Predicting state-level asthma mortality from U.S. census data, and estimating the causal effect of PM2.5 air pollution on asthma prevalence.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-GLM-4B8BBE)
![PyMC3](https://img.shields.io/badge/PyMC3-Bayesian-1F4E79)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Course](https://img.shields.io/badge/UC%20Berkeley-Data%20C102-003262)

<img src="docs/images/prevalence-vs-pm25.png" alt="Asthma prevalence vs PM2.5" width="380">
<img src="docs/images/mortality-by-race.png" alt="Asthma mortality by race" width="460">

</div>

## Overview

Final project for **UC Berkeley Data C102 (Data, Inference, and Decisions), Spring 2023**, on chronic disease and air quality.
We combined CDC asthma indicators, American Community Survey census data, and CDC PM2.5 air-quality data to answer two questions:

1. **Prediction:** Can we predict a state's age-adjusted asthma mortality (cases per million) from its annual census profile?
   We compared frequentist GLMs, Bayesian GLMs, and tree-based models.
2. **Causal inference:** What is the causal effect of high mean daily PM2.5 exposure on asthma prevalence in U.S. states?
   We estimated it with propensity scores and inverse propensity weighting (IPW).

The full write-up is in [`reports/Data_C102_Final_Project.pdf`](reports/Data_C102_Final_Project.pdf).

## Highlights

- Merged **3 public datasets** at state-by-year granularity, including aggregating a 100M+ row daily PM2.5 dataset down to state-year means
- Checked GLM assumptions explicitly: linearity, normality of residuals (which motivated a log transform of the outcome), multicollinearity (VIF filtering), Durbin-Watson autocorrelation (1.97), and homoscedasticity
- Compared **frequentist GLM vs. Bayesian GLM (PyMC3) vs. decision tree / random forest**, all scored by out-of-sample RMSE
- Built a causal DAG and adjusted for **10 confounders** with a logistic-regression propensity model, trimmed IPW, and bootstrap uncertainty

## Results

### Question 1: Predicting asthma mortality (GLM vs. nonparametric)

The outcome is the log of overall age-adjusted asthma mortality per million (`log_OVR`). Test RMSE is on the log scale:

| Model | Train RMSE | Test RMSE |
|---|---|---|
| Frequentist GLM (Gaussian, identity link), transformed features | 0.1996 | 0.1668 |
| **Frequentist GLM (Gaussian, identity link), untransformed filtered features** | **0.1864** | **0.1586** |
| Frequentist GLM, transformed features + PM2.5 (2010–2014 only) | 0.3032 | 0.2298 |
| Decision tree, all features | 0.0 | 0.2115 |
| Random forest, selected features | 0.0630 | 0.1544 |
| **Random forest, all features** | **0.0630** | **0.1476** |

- The **random forest with all features and a log-transformed outcome** had the lowest test error. The untransformed frequentist GLM was the best interpretable model.
- The best **Bayesian GLM** (flat prior, normal likelihood, untransformed filtered features) had the cleanest posterior predictive check, and its coefficient HDIs lined up with the best frequentist model.
- Adding PM2.5 as a feature cut the dataset from 390 to 153 rows. The PM2.5 terms were not significant.
- In the EDA, Black non-Hispanic residents and women had higher average asthma mortality per million than other groups.

| GLM: actual vs. predicted | Bayesian posterior predictive check |
|---|---|
| <img src="docs/images/glm-actual-vs-predicted.png" width="380"> | <img src="docs/images/bayesian-posterior-predictive-check.png" width="420"> |

### Question 2: Causal effect of PM2.5 on asthma prevalence (IPW)

- **Treatment:** a state-year with an annualized mean daily PM2.5 concentration **> 10 μg/m³**. 22.45% of state-years were treated.
- **Outcome:** age-adjusted asthma prevalence (%).
- **Confounders:** share of households heating with coal or coke and with wood; commuting by walking; working from home; employment in
  construction, manufacturing, and transportation; share female; share white; and share below the poverty level.
- Before adjustment, prevalence and PM2.5 showed a weak **negative**, non-significant correlation.
- After adjustment, **trimmed IPW (propensity scores in [0.05, 0.95])** gave an estimated **ATE of +0.82 percentage points** in asthma prevalence.
- A bootstrap with 1,000 resamples gave a **95% CI of [−3.393, 5.117]** (estimator variance ≈ 4.72). The interval includes 0, so the report
  calls for more study with finer-grained data before treating the effect as confirmed.

| Prevalence vs. PM2.5 (unadjusted) | Prevalence by gender |
|---|---|
| <img src="docs/images/prevalence-vs-pm25.png" width="360"> | <img src="docs/images/prevalence-by-gender.png" width="420"> |

| Propensity model calibration | Trimming threshold trade-off | Bootstrapped ATE |
|---|---|---|
| <img src="docs/images/propensity-calibration.png" width="280"> | <img src="docs/images/ipw-trimming-tradeoff.png" width="300"> | <img src="docs/images/bootstrap-ate.png" width="260"> |

## Data

| Dataset | Source | Used for |
|---|---|---|
| U.S. Chronic Disease Indicators: Asthma (2010–2021) | [CDC](https://chronicdata.cdc.gov/Chronic-Disease-Indicators/U-S-Chronic-Disease-Indicators-Asthma/us8e-ubyj) | Mortality (Q1) and prevalence (Q2) outcomes |
| American Community Survey 1-Year Data Profiles (2010–2019, 2021) | [U.S. Census Bureau API](https://www.census.gov/data/developers/data-sets/acs-1year.html) | Predictors (Q1) and confounders (Q2) |
| Daily Census Tract-Level PM2.5 Concentrations, 2011–2014 | [CDC](https://data.cdc.gov/Environmental-Health-Toxicology/Daily-Census-Tract-Level-PM2-5-Concentrations-2011/fcqm-xrf4) | Treatment (Q2) |
| State FIPS codes | [kjhealy/fips-codes](https://github.com/kjhealy/fips-codes) | Joining datasets by state |

The raw CSVs are not included in this repo because of their size.

## Project Structure

```
Asthma-Prevalence-Analysis-and-Modeling/
├── notebooks/
│   ├── GLM.ipynb                 # EDA, data merging, frequentist/Bayesian GLMs, decision tree, random forest
│   └── causal_inference.ipynb    # PM2.5 + asthma merge, propensity scores, trimmed IPW, bootstrap
├── reports/
│   └── Data_C102_Final_Project.pdf   # Final project report
└── docs/images/                  # Figures extracted from the notebooks for this README
```

## Getting Started

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn pymc3 arviz jupyter
jupyter notebook notebooks/
```

The notebooks expect the CSVs listed above in the working directory. `GLM.ipynb` reads `us_chronic_asthma.csv`, `2010.csv`–`2021.csv`, `fips.csv`, and `pm25_by_year_state.csv`.
`causal_inference.ipynb` was run on Google Colab and reads from `/content/`. The Bayesian models use **PyMC3**, the legacy pre-PyMC v4 API.

## Tech Stack

Python, pandas, NumPy, seaborn/matplotlib, statsmodels (GLM, VIF, Durbin-Watson), PyMC3 + ArviZ (Bayesian regression),
scikit-learn (decision tree, random forest, logistic regression, calibration).

## Acknowledgments

Team project for UC Berkeley **Data C102**, Spring 2023, by **David Shen, Kaixin Lei, Oscar Li, and Lucy (Xiaomeng) Xu**.
Data from the CDC and the U.S. Census Bureau.
