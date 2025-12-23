# Quantitative Finance & Risk Analytics Calculator Hub

Thi is a comprehensive interactive web-based toolkit for financial analysts, quantitative analysts, and risk managers. It provides calculators and simulators for pricing derivatives, managing risk, modeling stochastic processes, and analyzing fixed income and credit instruments.  



## Features

### 1. Futures Pricing
- **Cost of Carry Model**: Computes fair futures prices considering spot price, risk-free rate, and storage/dividend costs.
- **Dynamic Visualization**: Graphs futures price evolution over time.

### 2. Option Pricing
- **European Options (Black-Scholes)**: Calculates call option price, d₁, and d₂.
- **Digital Options**: Computes digital call and put prices with payoff visualization.

### 3. Stochastic Models
- **Geometric Brownian Motion (GBM) Simulator**: Simulates asset price paths, calculates statistics (mean, min, max, std dev), and plots multiple simulations.
- **Monte Carlo Simulation**: Discrete simulation of GBM for pricing or scenario analysis.

### 4. Risk Management
- **Value at Risk (VaR)**: Computes portfolio VaR with dynamic Z-score display and assumptions.
- **Risk-Neutral Pricing**: Prices derivatives using discounted expected payoff under the risk-neutral measure.

### 5. Structured Products
- **Structured Notes Pricing**: Calculates structured note value based on fixed component, participation rate, and underlying performance.
- **Commodity-Linked Bonds**: Calculates bond prices sensitive to commodity price changes.
- **Bond Pricing**: Computes traditional bond price from coupon, face value, yield, and periods.

### 6. Credit & Statistics
- **Altman Z-Score**: Credit risk assessment for firms.
- **Basic Statistics**: Expected value, variance, standard deviation, and linear regression.

## Key Assumptions
- Continuous compounding and no arbitrage.
- Markets are frictionless and complete.
- Stochastic processes assume normally distributed random shocks.
- Risk-free rate and volatility are constant over the horizon.


## How to Use
Open `index.html` in a web browser.

## Technologies
- **HTML/CSS/JavaScript**: Core frontend development.
- **MathJax**: For rendering mathematical formulas.
- **Canvas API**: For plotting GBM and futures simulation charts.
- Optional: Can integrate **Chart.js** or **Plotly.js** for enhanced visualization.


**Author:** Ha Nguyen  
