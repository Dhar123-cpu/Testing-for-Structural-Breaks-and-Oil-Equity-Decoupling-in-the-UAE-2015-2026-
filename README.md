# UAE Stock Market vs. Brent Crude: Did They Actually Decouple? (2015–2026)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15Eet3rYCYjuL9Crxd9CzDyMJNhJjQC20?usp=sharing)

Hey! I'm Dharshith, an 11th-grade student living in Abu Dhabi, UAE. 

Growing up here, everyone always assumes that whenever oil prices tank or spike, local UAE stocks automatically follow. Between 2021 and 2026, though, I noticed that wasn't really happening anymore—our local markets stayed super resilient even when Brent crude was all over the place. So, I built a Google Colab notebook to actually test the math behind this and see if UAE equities truly decoupled from oil.

---

## Run It Directly in Your Browser

You don't need to install anything locally—just click the badge above or open the notebook directly via this link:
- **Google Colab Notebook:** [Decoupling_UAEmarkets_Brent.ipynb](https://colab.research.google.com/drive/15Eet3rYCYjuL9Crxd9CzDyMJNhJjQC20?usp=sharing)[cite: 2]

Once it opens, hit **Runtime → Run all**. Colab already has `yfinance`, `pandas`, `numpy`, and `matplotlib` preinstalled, and the notebook installs `ruptures` automatically in the break-test cell.

---

## What This Notebook Does (`Decoupling_UAEmarkets_Brent.ipynb`)

Here is what the code runs step-by-step:

1. **Data Collection (`yfinance`)**: Pulls daily closing prices from January 2015 to November 2026 for:
   - **Brent Crude Oil Futures** (`BZ=F`)
   - **iShares MSCI UAE ETF** (`UAE`)
2. **Data Cleaning & Returns**: Inner-joins the trading dates to drop non-overlapping market holidays (giving **2,987 matching trading days**) and computes daily percentage returns and log returns.
3. **Normalized Price Trajectory**: Indexes both assets to a baseline of `100` starting in 2015 to visually compare long-term divergence around the **2021 pivot window**.
4. **1-Year Rolling Correlation**: Calculates a 252-trading-day rolling correlation window:
   - **Before 2021**: Average correlation was **0.287** (moved together pretty closely).
   - **After 2021**: Average correlation dropped to **0.042** (basically independent).
5. **Bai-Perron Structural Break Detection (`ruptures`)**: Uses dynamic programming (`rpt.Dynp` with a linear model and a `0.15` minimum regime trimming size) to find exact structural break dates without guessing them beforehand—pinpointing major regime shifts like **March 2020** and **August 2023**.

---

## Files in This Repo

- `Decoupling_UAEmarkets_Brent.ipynb` — The Google Colab notebook with all data fetching, rolling correlations, structural break tests, and plotting code.
- `normalized_trajectory.png` — High-res chart comparing Brent crude vs. UAE ETF performance (Baseline = 100).
- `rolling_correlation_decoupling.png` — High-res chart showing the 252-day rolling correlation collapsing after 2021.

---

## Acknowledgments & Academic Shoutouts

I am deeply grateful to the academic correspondents who generously responded to my emails and provided invaluable guidance on time-series econometrics:

* **Prof. Dr. Rudi Zagst (TU Munich):** For introducing me to financial risk modeling and regime-switching dynamics[cite: 1].
* **Prof. Pierre Perron (Boston University):** For clarifying the algorithmic implementation, trimming parameters, and personally recommending the Bai-Perron structural break test framework[cite: 1].
* **Prof. Yicong Lin (VU Amsterdam):** For advice on robust HAC standard errors and cointegration testing[cite: 1].
* **Prof. Luc Bauwens (UCLouvain):** For structural insights on multivariate GARCH architectures[cite: 1].
* **Prof. Atsushi Inoue (Vanderbilt University):** For guidance on bootstrap inference in non-stationary time series[cite: 1].

---

*If you're a student or researcher playing around with financial time series in Colab, feel free to fork this repo or make a copy of the Colab notebook for your own projects!*
