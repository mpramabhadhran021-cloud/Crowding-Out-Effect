# Data Sources

All data are U.S. annual macroeconomic series retrieved from **FRED** (Federal Reserve Economic Data), maintained by the Federal Reserve Bank of St. Louis. FRED aggregates official statistics from the Bureau of Economic Analysis (BEA), the Office of Management and Budget (OMB), and the Federal Reserve Board of Governors. Data were accessed in August 2026.

| Raw file | FRED Series ID | Description | Units | Native frequency | Source page |
|---|---|---|---|---|---|
| `gfdegdq188s.csv` | `GFDEGDQ188S` | Federal Debt: Total Public Debt as % of GDP | % of GDP | Quarterly | https://fred.stlouisfed.org/series/GFDEGDQ188S |
| `gdp.csv` | `GDP` | Gross Domestic Product (nominal) | Billions of USD | Quarterly | https://fred.stlouisfed.org/series/GDP |
| `gdpc1.csv` | `GDPC1` | Real Gross Domestic Product (chained 2017 $) | Billions of USD | Quarterly | https://fred.stlouisfed.org/series/GDPC1 |
| `gpdia.csv` | `GPDIA` | Gross Private Domestic Investment | Billions of USD | Annual | https://fred.stlouisfed.org/series/GPDIA |
| `riflgfcy10na.csv` | `RIFLGFCY10NA` | 10-Year Treasury Constant Maturity Rate | % | Annual | https://fred.stlouisfed.org/series/RIFLGFCY10NA |

**Underlying agencies:** GDP, real GDP, and private investment originate from the BEA's National Income and Product Accounts (NIPA). Federal debt originates from U.S. Treasury / OMB data. The 10-year Treasury yield originates from the Federal Reserve Board (H.15 release).

**Revisions:** FRED series, particularly NIPA-based measures (GDP, GDPC1, GPDIA), are periodically revised by the source agencies as new source data becomes available. Figures in this project reflect the vintage available at the time of retrieval (August 2026) and may differ slightly from current FRED values.

**Derived variables** (constructed in `notebooks/01_data_and_eda.ipynb`, not raw FRED series):

- `Private_Investment_pct_GDP` = Private Investment ÷ Nominal GDP × 100
- `GDP_Deflator` = Nominal GDP ÷ Real GDP × 100
- `Inflation_Rate` = year-over-year % change in `GDP_Deflator`
- `GDP_Growth_Rate` = year-over-year % change in real GDP

See `notebooks/01_data_and_eda.ipynb`, Section 2, for the full cleaning and aggregation methodology.
