# Sovereign Credit Ratings: Macro Fundamentals vs. Colonial Legacy

## Research Question

Do sovereign credit ratings reflect only current macroeconomic fundamentals, or does colonial legacy retain independent explanatory power even after controlling for standard economic indicators?

## Authors

- Ian Work -- Data Collection and Assembly
- Yaren Mistacoglu -- Econometric Baseline
- Carlos Navarro -- Machine Learning Comparison
- Muhammed Bakr -- Analysis and Writeup

---

## Quick Start

### Option 1: Single Notebook (Recommended)

The `Econ148_Final_Complete.ipynb` notebook is a combination of all of the different works from data cleaning and analysis done by our team, which was fed into an LLM and put together using AI. You can find all of our separate individual works in the zip file, but this is a complete notebook that has been formatted using AI and is designed to just take the raw inputs in and get the same results that we got.

1. Place the three raw CSVs from `Data/raw/` in the same directory as the notebook
2. Run All cells -- no manual intervention required

### Option 2: Start from the Master Panel

For the simplest way to reproduce the analysis without re-running the cleaning pipeline:

1. Navigate to `Data/Cleaned/` and download `master_panel.csv`
2. Open `Notebooks/Analysis/Combined_Notebook.ipynb`
3. Import the master panel dataframe and run all cells

### Option 3: Full Granular Pipeline

To trace the entire workflow from raw data through final results:

1. Navigate to `Data/raw/` and download the three source files: `COLDAT_colonies.csv`, `S&Pdata.csv`, `WEO_Data_ISO.csv`
2. Run the cleaning notebooks in `Notebooks/Cleaning and merge/`:
   - `Colonial_dataclean.ipynb` uses `COLDAT_colonies.csv` + `S&Pdata.csv` and produces `sp_colonial_clean.csv`
   - `WEO_Final_cleaning-DataCleaning.ipynb` uses `WEO_Data_ISO.csv` and produces `weo_clean_iso.csv`
3. Run `master_merge.ipynb`, which takes both cleaned CSVs and produces `master_panel.csv`
4. With the master panel ready, run the analysis notebooks in `Notebooks/Analysis/`:
   - `EDA_and_summary_Stats.ipynb` for descriptive analysis and visualizations
   - `OrderedLogit.ipynb` for the econometric baseline
   - `XGBoost_Analysis.ipynb` for the machine learning comparison

---

## Project Structure

```
Econ148_Final/
|
|-- Econ148_Final_Complete.ipynb        # Single reproducibility notebook (AI-formatted)
|
|-- Data/
|   |-- raw/
|   |   |-- WEO_Data_ISO.csv           # IMF World Economic Outlook
|   |   |-- S&Pdata.csv                # S&P sovereign credit ratings
|   |   |-- COLDAT_colonies.csv        # Colonial Dates Dataset (Becker, 2021)
|   |-- Cleaned/
|   |   |-- weo_clean_iso.csv          # Cleaned WEO macro indicators
|   |   |-- sp_colonial_clean.csv      # S&P ratings merged with colonial data
|   |   |-- master_panel.csv           # Final merged panel (1,061 obs x 13 vars)
|
|-- Notebooks/
|   |-- Cleaning and merge/
|   |   |-- Colonial_dataclean.ipynb    # S&P + COLDAT cleaning and merge
|   |   |-- WEO_Final_cleaning.ipynb    # IMF WEO cleaning pipeline
|   |   |-- master_merge.ipynb          # Merging WEO + S&P/COLDAT
|   |-- Analysis/
|   |   |-- EDA_and_summary_Stats.ipynb # Summary statistics and visual EDA
|   |   |-- OrderedLogit.ipynb          # Ordered logit baseline (full + reduced)
|   |   |-- XGBoost_Analysis.ipynb      # XGBoost regression comparison
|   |   |-- Combined_Notebook.ipynb     # Load master panel and run all analysis
|
|-- report/
|   |-- final_report.tex                # LaTeX writeup
|
|-- README.md
```

---

## Data Sources

| Source | Description | Access |
|--------|-------------|--------|
| IMF WEO | GDP growth, GDP deflator, GDP per capita (PPP), gov revenue, gov expenditure, fiscal balance | [IMF WEO Database](https://www.imf.org/en/publications/weo/weo-database/2025/april/download-entire-database) |
| S&P Ratings | Sovereign credit ratings for 118 countries | Provided in assignment (Track A) |
| COLDAT | Colonial legacy indicators (colonizer identity, binary colonial dummy) | [Harvard Dataverse](https://doi.org/10.7910/DVN/T9SDEW) |

## Panel Summary

- **Observations:** 1,061
- **Countries:** 118
- **Years:** 2015--2023
- **Dependent variable:** S&P credit rating score (1 = AAA, 19 = CCC-)
- **Missing values:** None after cleaning

---

## Methods

### Econometric Baseline: Ordered Logit

Following Cantor and Packer (1996), we estimate an ordered logit model treating the credit rating as an ordinal dependent variable. Two specifications:

- **Full model:** All six macro controls + colonial dummy + colonizer identity dummies. Note: convergence issues arise due to multicollinearity between gov revenue and expenditure (r = 0.92).
- **Reduced model:** GDP deflator, GDP growth, GDP per capita, and colonial dummy with standardized variables. Converges successfully.

### ML Comparison: XGBoost Regression

An XGBoost regressor is trained on macro controls plus one-hot encoded colonizer dummies using 5-fold cross-validation. Feature importance scores reveal which variables the model relies on most for prediction, providing a non-parametric comparison to the ordered logit coefficients. The model achieves a mean cross-validated MAE of 3.09.

---

## Dependencies

```
pandas
numpy
matplotlib
seaborn
statsmodels
scikit-learn
xgboost
pycountry
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn xgboost pycountry
```

---

## AI Usage Disclosure

AI (Claude, Anthropic) was used for the following tasks:

- Code documentation (markdown cells in notebooks)
- EDA visualization templates
- Writing assistance for the LaTeX report (data source descriptions, cleaning methodology, EDA interpretation)
- LaTeX formatting
- Consolidation of individual team notebooks into the single `Econ148_Final_Complete.ipynb`

Core data cleaning, merging logic, and model code were written by the team. All AI-generated content was reviewed by team members for accuracy. No custom agent.md or skill.md files were used.

---

## References

- Cantor, R. and Packer, F. (1996). Determinants and Impact of Sovereign Credit Ratings. *Economic Policy Review*, 2(2).
- Becker, B. (2019). Colonial Dates Dataset (COLDAT). Harvard Dataverse. https://doi.org/10.7910/DVN/T9SDEW
