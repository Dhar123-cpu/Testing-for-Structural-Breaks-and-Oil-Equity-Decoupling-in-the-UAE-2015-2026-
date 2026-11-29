# UAE Stock Market vs. Brent Crude: Did They Actually Decouple? (2015–2026)

Hey! I'm Dharshith, an 11th-grade student living in Abu Dhabi, UAE. 

Growing up here, everyone always assumes that whenever oil prices tank or spike, local UAE stocks automatically follow. Between 2021 and 2026, though, I noticed that wasn't really happening anymore—our local markets stayed super resilient even when Brent crude was all over the place. So, I wrote a Python script to actually test the math behind this and see if UAE equities truly decoupled from oil.

---

## What This Notebook Does (`Decoupling_UAEmarkets_Brent.ipynb`)

This repository contains the Google Colab / Jupyter notebook for my empirical research paper. Here is what the code runs step-by-step:

1. **Data Collection (`yfinance`)**: Pulls daily closing prices from January 2015 to November 2026 for:
   - **Brent Crude Oil Futures** (`BZ=F`)
   - **iShares MSCI UAE ETF** (`UAE`)
2. **Data Cleaning & Returns**: Inner-joins the trading dates to drop non-overlapping market holidays (giving **2,987 matching trading days**) and computes daily percentage returns and log returns.
3. **Normalized Price Trajectory**: Indexes both assets to a baseline of `100` starting in 2015 to visually compare long-term divergence around the **2021 pivot window**.
4. **1-Year Rolling Correlation**: Calculates a 252-trading-day rolling correlation window. 
   - **Before 2021**: Average correlation was **0.287** (moved together pretty closely).
   - **After 2021**: Average correlation dropped to **0.042** (basically independent).
5. **Bai-Perron Structural Break Detection (`ruptures`)**: Uses dynamic programming (`rpt.Dynp` with a linear model and a `0.15` minimum regime trimming size) to find exact structural break dates without guessing them beforehand—pinpointing major regime shifts like **March 2020** and **August 2023**.

---

## How to Run It Yourself

You can open `Decoupling_UAEmarkets_Brent.ipynb` directly in **Google Colab** or run it locally:

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/yourusername/uae-brent-decoupling.git](https://github.com/yourusername/uae-brent-decoupling.git)
   cd uae-brent-decoupling
