# Predictive Paradox: Advanced Time Series Forecasting & Volatility-Weighted Capital Allocation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep_Learning-orange)
![Quantitative Finance](https://img.shields.io/badge/Domain-Quantitative_Finance-success)

## 📌 Project Overview
This repository contains the end-to-end codebase and mathematical analysis for a quantitative capital allocation strategy. The objective was to analyze an 8-asset universe of Indian Equities (NSE) spanning from January 2021 to December 2025, and optimally deploy a virtual ₹10,00,000 portfolio. 

By replacing standard linear autoregressive models with deep learning (LSTM) for momentum forecasting, and replacing static standard deviation with conditional variance (GARCH) for risk management, this project successfully constructed a mathematically defensible portfolio that extracted alpha while strictly constraining downside risk.

**📊 Final 24-Hour Portfolio Performance:** +₹5,972.04 (+0.60%)

---

## 📑 Links & Documentation
* 📄 **[Read the Full 10-Page Analytical Report Here](./Analytical_and_Final_Report.pdf)**

---

## 🔬 Methodology & Pipeline

### 1. Universe Selection & Preprocessing
* Curated a structurally diverse 8-stock universe across Banking, IT, FMCG, Pharma, and Conglomerate sectors to ensure distinct variance profiles.
* Executed **Augmented Dickey-Fuller (ADF) tests** to prove non-stationarity, applying first-order differencing (log returns) to stabilize the dataset.

### 2. Time Series Forecasting: ARIMA vs. LSTM
* **Linear Baseline:** Deployed an Auto-ARIMA optimizer minimizing AIC. The model defaulted to a `(0,0,0)` white-noise output, failing to capture the non-linear shocks of the Indian equity market.
* **Deep Learning Engine:** Constructed a defensive **Long Short-Term Memory (LSTM)** neural network.
  * Implemented `MinMaxScaler` to prevent activation saturation.
  * Applied `Dropout(0.2)` layers to mathematically force generalization and prevent overfitting.
  * Leveraged Early Stopping monitoring validation loss.
  * **Result:** The LSTM achieved correct Directional Accuracy on 75% of the portfolio.

### 3. Risk & Trend Analysis
* **Macro Trend:** Applied **Seasonal Trend Loess (STL) Decomposition** to strip away 252-day annual seasonality and expose underlying asset trajectories.
* **Forward-Looking Risk:** Replaced backward-looking rolling standard deviation with a **GARCH(1,1)** model to calculate precise conditional variance for the next trading day, leveraging volatility clustering.

### 4. Portfolio Construction
* **Strategy C (Correlation Diversification):** Generated a Pearson correlation matrix and ran a spectral decomposition to extract **Eigen-portfolios**, isolating orthogonal sector risks from the primary Market Factor.
* **Strategy B (Volatility-Aware Sizing):** Synthesized the GARCH predictions using an **Inverse Volatility Weighting** formula to mathematically penalize cyclical assets and reward stable defensive anchors, sizing the final ₹10,00,000 distribution.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Deep Learning:** `TensorFlow` / `Keras`
* **Statistical Modeling:** `arch` (GARCH), `pmdarima` (Auto-ARIMA), `statsmodels` (STL/ADF)
* **Data Processing & Visualization:** `pandas`, `numpy`, `plotly` (Interactive Dashboards), `matplotlib`, `seaborn`
* **Data Source:** `yfinance`

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/jkhandelwalhcke/predictive-paradox.git](https://github.com/yourusername/predictive-paradox.git)
   cd predictive-paradox
