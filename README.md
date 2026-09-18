# The Crowding-Out Effect

## What is this project?

This project studies the relationship between government debt and private investment in the United States.

The idea is based on the crowding-out hypothesis: higher government borrowing may reduce private investment.

## Research Question

> Is higher government debt associated with lower private investment?

## Data

I use annual U.S. macroeconomic data from FRED for 1967–2025.

The main variables are federal debt as a share of GDP, private investment as a share of GDP, GDP growth, inflation, and the 10-year Treasury yield.

## Method

I use descriptive statistics, plots, simple and multiple regression, stationarity tests, regression diagnostics, Newey-West standard errors, a first-difference model, and an influence check.

I deliberately use relatively simple econometric methods so that the main relationships are easy to understand.

## Main Result

The simple regression shows a negative relationship between debt and private investment, but it is not statistically significant.

After adding GDP growth, inflation, and interest rates, the debt coefficient is still not statistically significant.

In this dataset, I do not find strong statistical evidence of a crowding-out relationship.

## Repository

data/ — raw and processed data
notebooks/01_data_and_eda.ipynb — data and exploration
notebooks/02_analysis.ipynb — regression and diagnostics
figures/ — plots
references/ — data sources

## How to Run

pip install -r requirements.txt
jupyter notebook notebooks/01_data_and_eda.ipynb

Run Notebook 1 before Notebook 2.

## Limitations

This is an observational single-country analysis and cannot establish causality. The sample is also relatively small for a macroeconomic regression.