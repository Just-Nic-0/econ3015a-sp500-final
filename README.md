# Can Machine Learning Beat "Always Up"? Predicting the S&P 500

ECON 3015A final project (Cal Poly, Fall 2026), by Nicholas Muller.

**Website:** https://just-nic-0.github.io/econ3015a-sp500-final/

Tests whether models using only past S&P 500 prices can predict the next day's direction well enough to beat buy-and-hold. Compares the Milestone 3–4 random forest (raw prices), an optimized random forest (11 return-based predictors, tree depth tuned on 2013–2019 validation data) and an ARIMA model, all on a held-out 2020–2026 test period.

## Files
- `ECON3015A_Final_SP500_Muller_vf.ipynb`: the final notebook (analysis, validation, Documentation Log and AI Use Log).
- `figures/`: figures written by the notebook.
- `docs/`: the GitHub Pages website.

## Running the notebook
The notebook expects the course data file `sp500.csv` in the same folder. That file is not included here because it is course-supplied Yahoo Finance data. A similar file can be created with `yfinance` (`yf.Ticker("^GSPC").history(period="max")`), but results will differ slightly from the fixed course file.

Requirements: Python 3, pandas, numpy, scikit-learn, statsmodels, matplotlib, Jupyter.
