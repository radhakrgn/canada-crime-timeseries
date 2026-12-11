# Crime and Call Volumes Before and During COVID-19

Time-series analysis of monthly crime and police call volumes across Canadian municipalities, from March 2019 to June 2022. The work covers exploratory analysis, stationarity testing, and a comparative evaluation of eight forecasting model families on 22 crime and call categories reported by Statistics Canada.

![Monthly crime and call volumes in Canadian municipalities](figures/monthly_volume_trend.png)

## Overview

The pandemic changed the volume and mix of demand on police services, but not uniformly. Shoplifting collapsed while welfare-check calls climbed. This project asks three questions of monthly counts from 15 municipal agencies: can each series be characterised statistically, how well can it be forecast from its own history, and does adding the pandemic as an external signal improve that forecast?

The analysis works in three passes. First, descriptive profiling of the dataset to establish scale and concentration. Second, statistical testing to determine whether each series is stationary, which dictates the model family that can be applied to it. Third, a head-to-head comparison of candidate models per series, scored on held-out months.

- **22** crime and call categories, **19** reporting agencies in the source table, with the modelling restricted to the **15** municipal agencies
- **40** monthly observations per series, March 2019 to June 2022
- **8** model families benchmarked, split between stationary and non-stationary techniques
- **32 / 8** month train-validation split, standard for short monthly series

## Key findings

Shoplifting fell 45% and dangerous driving causing death or bodily harm fell 37% against the pre-pandemic baseline, consistent with retail closures and reduced road traffic. Call volumes moved the other way: child welfare checks rose 44% and general welfare checks rose 24%, consistent with school closures and families unable to visit elderly relatives.

![Percentage change in volume during the pandemic](figures/pandemic_change.png)

| Series | Mean monthly change |
|---|---|
| Shoplifting | −45.3% |
| Dangerous operation causing death or bodily harm | −37.2% |
| Total robbery | −28.2% |
| Calls for service, child welfare check | +43.8% |
| Calls for service, check welfare general | +23.7% |

These are before-and-after mean comparisons of monthly totals across the 15 municipal agencies, not causal estimates. The direction of each shift lines up with a plausible operational driver, which is what makes the result usable rather than merely statistically visible.

## Approach

**Data preparation.** The Statistics Canada extract arrives with a description block below the data and non-numeric missing markers, which are stripped and coerced respectively. Municipal agencies are isolated with a string filter on the geography field, then aggregated to a single monthly national series per crime and call category.

**Stationarity testing.** Each aggregated series is run through an Augmented Dickey-Fuller test at the 5% threshold. Eight series returned stationary and fourteen non-stationary. ACF and PACF plots on the stationary series inform lag selection, while rolling mean and rolling variance plots visually confirm non-stationarity on the rest.

**Model comparison.** Stationary series were fitted with autoregressive, ARMA, Holt-Winters and SARMA models. Non-stationary series were fitted with ARIMA, SARIMA, ARIMAX and SARIMAX, where the last two include the pandemic period as an exogenous regressor. Hyperparameters were searched over plausible ranges rather than fixed, and every candidate was scored on the same held-out window.

**Evaluation.** Root mean squared error, mean absolute error and mean absolute percentage error. RMSE and MAE were more informative on low-count series where percentage error explodes; MAPE was more informative on high-volume series. Reporting both prevents a single metric from flattering a model that misses the large movements.

## Results

| Series class | Models benchmarked | Selected | Example performance |
|---|---|---|---|
| Stationary (8 series) | AR, ARMA, Holt-Winters, SARMA | SARMA | 1.89 RMSE / 1.61 MAE on dangerous operation |
| Non-stationary (14 series) | ARIMA, SARIMA, ARIMAX, SARIMAX | SARIMAX | 4.63% MAPE on fraud and identity theft |

Two observations held across the comparison. SARMA edged out ARMA even with every seasonal parameter set to zero, which points to differences in the optimisation routine between the two implementations rather than to genuine seasonality in the data. Separately, adding the pandemic indicator as an exogenous regressor improved most of the non-stationary series against their ARIMA baseline, with the largest gains on robbery and on mental health apprehension calls, though it slightly worsened a handful of low-noise series.

The one category the models could not fit was provincial and territorial acts related to COVID-19. That series only exists from March 2020 onward, so it has too few observations to estimate a model, and it is reported here as a limitation rather than a result.

## Repository contents

```
.
├── data/
│   └── covid-crime-monthly-2019-2022.csv      Monthly counts, 15 municipal agencies
├── notebooks/
│   ├── 01_descriptive_analysis.ipynb          Profiling, aggregation, stationarity tests
│   ├── 02_stationary_series_models.ipynb      AR, ARMA, Holt-Winters, SARMA
│   └── 03_nonstationary_series_models.ipynb   ARIMA, SARIMA, ARIMAX, SARIMAX
├── figures/                                   Charts used in this document
├── report/
│   └── covid-crime-time-series-paper.pdf      Full write-up with all result tables
├── slides/
│   └── covid-crime-presentation.pptx          Presentation deck
└── requirements.txt
```

The report is the primary document. It contains the complete result tables for all eight models across all 22 categories, the accuracy metric definitions, and the full discussion. The notebooks are the working record behind it, saved with outputs so the results are visible without running anything.

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in numbered order. Each one reads the dataset from `data/` with a relative path, so launch Jupyter from the repository root or from the `notebooks/` directory and the paths will resolve.

## Data

Source: Statistics Canada, [Table 35-10-0169-01](https://www150.statcan.gc.ca/t1/tbl1/en/cv.action?pid=3510016901), incidents of crime and calls for service by municipal police service. The extract used here covers March 2019 to June 2022 and is included in this repository so the analysis is reproducible. Reuse of the underlying data is governed by the Statistics Canada Open Licence.

Missing values appear in the source as `..` and are treated as null throughout, which is why some categories carry fewer than 40 usable observations after aggregation.

## Limitations

The dataset covers 15 municipalities out of more than 5,000 in Canada, over roughly three years. It is a sample of the country, not a census, and the forecasts should not be read as national trends. Missing values in several categories reduce the effective sample further.

The model set is classical time-series only. No machine learning models were applied, and no external regressors beyond a pandemic indicator were tested, so there is no claim that these are the best achievable forecasts. A larger dataset with richer covariates would support more.

## Author

Gautham Radhakrishnan Nair, Department of Computer Science and Mathematics, Algoma University. Supervised by Dr. Zamilur Rahman.

Completed in 2025.
