# Can Past Prices Time the S&P 500?

ECON 3015A final project (Cal Poly, Fall 2026), by Nicholas Muller.

**Website:** https://just-nic-0.github.io/econ3015a-sp500-final/

A Random Forest that predicts next-day S&P 500 direction (the course baseline, adapted from Dataquest's S&P 500 walkthrough) is rebuilt with scale-free log-return predictors. It is tuned for net investment return on 2014–2019 validation years, then tested once on 2020–2026 against buy-and-hold.

## Files
- `ECON3015A_Final_SP500_Muller.ipynb`: the final notebook (analysis, validation, Documentation Log and AI Use Log).
- `figures/`: figures written by the notebook.
- `docs/`: the GitHub Pages website.

## Running the notebook
The notebook expects the course data file `sp500.csv` in the same folder. That file is not included here because it is course-supplied Yahoo Finance data. A similar file can be created with `yfinance` (`yf.Ticker("^GSPC").history(period="max")`), but results will differ slightly from the fixed course file.

Requirements: Python 3, pandas, numpy, scikit-learn, matplotlib, Jupyter.
