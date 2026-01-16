# Systematic Risk Estimation and Portfolio Performance Analysis using Econometric Models

This project analyzes the systematic risk (β) and performance characteristics of two stocks (Aegean, Motoroil), Bitcoin, and their equally‑weighted 
portfolios using OLS regression models in EViews. The study evaluates how each asset responds to movements in the Greek stock market index (DLI) and 
compares static and dynamic performance ratios.

---

## 📊 Objectives

- Estimate β (systematic risk) for:
  - Bitcoin  
  - Aegean Airlines  
  - Motoroil  
  - Stock‑only portfolio  
  - Mixed portfolio (stocks + Bitcoin)
- Compare systematic vs. idiosyncratic risk using R²
- Evaluate static performance ratios (mean / standard deviation)
- Analyze dynamic performance ratios over time
- Visualize distributions and regression outputs

---

## 🧠 Methodology

- Daily returns computed for all assets (2021–2024)
- Market model estimated via OLS:
  
  

\[
  R_i = \alpha + \beta R_m + \epsilon
  \]



- β interpreted as systematic risk relative to the Greek market index (DLI)
- Construction of:
  - **Portfolio 1:** Aegean + Motoroil (50–50)
  - **Portfolio 2:** Aegean + Motoroil + Bitcoin (33–33–33)
- Performance evaluation:
  - Static ratio = Mean / Std. Dev.
  - Dynamic ratio = Rolling performance indicator

---

## 📈 Key Results

- **Bitcoin:** β ≈ 0.66 → lower systematic risk  
- **Aegean:** β ≈ 1.03 → higher sensitivity to market movements  
- **Motoroil:** β ≈ 0.95  
- **Portfolio 1:** β ≈ 0.99  
- **Portfolio 2:** β ≈ 0.87 → diversification reduces systematic risk  
- **Best static performance:** Market index (≈ 0.050)

---

## 🛠️ Tools & Skills

- OLS Regression (EViews)  
- Systematic Risk Estimation (Beta)  
- CAPM Concepts  
- Portfolio Theory  
- Time Series Structuring  
- Performance Ratio Analysis  
- Data Cleaning & Visualization  

---

## 🏫 Academic Context

University of Macedonia  
MSc in Information Systems  
Course: Financial Econometrics / Risk Analysis  
Year: 2025