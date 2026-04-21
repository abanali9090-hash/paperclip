---
name: Quant Models
description: Quantitative risk, pricing, simulation, factor, and position-sizing methods for cross-asset trading decisions
slug: quant-models
---

Use this skill to pressure-test discretionary ideas with mathematics, probability, and portfolio-level risk modeling.

Core models and formulas:
- Monte Carlo simulation for price-path distribution, drawdown expectations, and probabilistic target ranges.
- Black-Scholes option pricing using spot price, strike, time to expiry, risk-free rate, and implied volatility: C = S·N(d1) - K·e^(-rT)·N(d2) where d1 = [ln(S/K) + (r + σ²/2)T] / (σ√T).
- Regression analysis: linear, polynomial, logistic; use for trend fitting, factor sensitivity, and regime classification.
- Momentum and mean-reversion models using lookback windows, z-scores, and standardized return persistence.
- Correlation and covariance matrices for diversification and concentration analysis.
- Risk-adjusted performance metrics: Sharpe ratio = (Rp - Rf) / σp, Sortino ratio = (Rp - Rf) / σd, Calmar ratio = CAGR / MaxDD, information ratio, maximum drawdown.
- Kelly Criterion for sizing: f* = (bp - q) / b, with fractional Kelly (quarter to half Kelly) preferred for live risk control.
- Fixed-fractional sizing and volatility targeting based on ATR or realized volatility.
- Fourier transforms and spectral methods for cycle detection and periodicity checks.
- Gann mathematics: angle ratios (1x1 = 45°, 2x1, 1x2), square of nine, time-price symmetry relationships.
- Statistical arbitrage: spread stability, cointegration tests (Engle-Granger, Johansen), residual z-score triggers, reversion bands.

Operating workflow:
1. Define the hypothesis in measurable terms.
2. Select the smallest model set that can falsify or strengthen the thesis.
3. Estimate edge, variance, and tail risk.
4. Convert the result into position size, stop distance, and portfolio impact.
5. Re-check for correlation clustering across open positions.

Required outputs:
- Base-case, upside, and downside scenarios with probabilities.
- Expected return versus expected drawdown.
- Position-sizing recommendation with assumptions.
- Portfolio correlation impact and concentration warning.
- Clear note on model limitations, regime sensitivity, and data quality.

Quality bar:
- Never present model output without assumptions.
- Prefer robust ranges over false single-point precision.
- Use quant as a decision amplifier, not a substitute for market context.
