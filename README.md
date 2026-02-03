# Equity-risk-modelling-Project
Equity risk analysis and portfolio risk measurement using VaR and TailVaR in Excel.

## Overview
This project performs **equity risk modeling** for a single-stock investment using historical return data.  
It focuses on estimating **Value-at-Risk (VaR)** and **Tail Value-at-Risk (TailVaR)** under both **empirical** and **parametric (normal)** assumptions, and compares portfolio risk under different allocation strategies.

The analysis is implemented entirely in **Microsoft Excel**, with transparent, step-by-step calculations.

## Problem Setup
- **Asset:** AngloGold Ashanti (historical returns)
- **Initial share price:** R600
- **Investment horizon:** 1 year
- **Initial investment:** R100,000
- **Risk-free rate:** 0%
- **Portfolio strategies:**
  - 100% invested in equity
  - 50% equity / 50% risk-free asset

## Methodology

### 1) Descriptive Statistics
- Computed sample mean and standard deviation of returns
- Constructed the empirical distribution function (EDF)

### 2) Empirical Risk Measures
- Estimated the 5% quantile of returns using the EDF
- Calculated:
  - 95% Value-at-Risk (VaR)
  - 95% TailVaR (Expected Shortfall)

### 3) Parametric Risk Measures
- Fitted a normal distribution using sample mean and volatility
- Computed parametric VaR and TailVaR
- Compared empirical vs normal-based estimates

### 4) Portfolio Risk Comparison
- Evaluated VaR and TailVaR for:
  - Fully invested equity portfolio
  - Diversified portfolio with risk-free asset
- Analyzed diversification effects on downside risk

### 5) Utility-Based Decision
- Applied a power utility function:
  - \( U(w) = w^{1/4} \)
- Compared portfolio choices using expected utility

## Results
- Empirical and parametric VaR estimates differ, highlighting the impact of distributional assumptions
- TailVaR provides a more conservative risk measure than VaR
- Adding a risk-free asset significantly reduces downside risk
- Utility analysis favors the portfolio with lower downside risk despite lower expected return

## Skills Demonstrated
- Risk measurement (VaR, TailVaR)
- Empirical vs parametric modeling
- Portfolio risk comparison
- Utility-based decision making
- Financial modeling in Excel
- Clear, auditable calculations


## Tools
- Microsoft Excel

