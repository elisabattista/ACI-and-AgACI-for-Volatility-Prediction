# Adaptive Conformal Inference and Online Aggregation for Financial Volatility Forecasting

This group project explores uncertainty quantification in financial volatility forecasting by combining GARCH-family models, Adaptive Conformal Inference (ACI) and an online expert aggregation approach inspired by Aggregated Adaptive Conformal Inference (AgACI).

Developed as part of the Time Series and Financial Time Series course at Sapienza University of Rome, the project investigates how prediction intervals can adapt to changing market conditions and distributional shifts.

## Motivation

Financial time series exhibit volatility clustering, heavy tails and time-varying distributions, making reliable uncertainty estimation particularly challenging.

Our objective was to explore how classical volatility models can be combined with adaptive conformal prediction methods to construct prediction intervals that respond to changes in the underlying data distribution.

## Data

The empirical analysis uses daily returns from Microsoft (MSFT) and the S&P 500 over the period 2015–2023. Squared returns are used as an observable proxy for conditional variance.

## Methodology

### 1. Volatility Modelling

We investigated the statistical properties of financial returns through:

- Autocorrelation analysis.
- Ljung–Box tests.
- ARCH-LM tests.
- Analysis of volatility clustering and conditional heteroskedasticity.

Nine model specifications were considered by combining three volatility models with three conditional distributions.

| Volatility Models | Conditional Distributions |
| --- | --- |
| sGARCH | Normal |
| eGARCH | Student-t |
| apARCH | Generalized Error Distribution (GED) |

Models were compared using log-likelihood, Akaike Information Criterion (AIC) and Bayesian Information Criterion (BIC).

Among the specifications considered, apARCH(1,1) with Student-t innovations achieved the lowest AIC, while eGARCH(1,1) with Student-t innovations achieved the lowest BIC.

The eGARCH(1,1) specification was selected for the main adaptive forecasting experiments, balancing model fit and parsimony.

### 2. Adaptive Conformal Inference (ACI)

We applied Adaptive Conformal Inference to GARCH-based variance forecasts to investigate prediction interval calibration under changing distributional conditions.

Unlike classical conformal prediction, ACI dynamically adjusts the miscoverage parameter in response to observed prediction errors.

The experiments considered:

- Adaptive and non-adaptive calibration.
- Simple and momentum-based updates.
- Normalized and non-normalized conformity scores.
- Different adaptation rates.

Particular attention was given to the adaptation parameter γ and its role in balancing responsiveness to distributional changes with the stability of prediction intervals.

### 3. Online Expert Aggregation

The choice of adaptation rate represents an important challenge in Adaptive Conformal Inference.

Inspired by AgACI, we explored an alternative approach based on combining multiple adaptive experts associated with different values of γ.

Rather than aggregating prediction interval bounds directly, our implementation aggregates the experts' adaptive miscoverage parameters using Bernstein Online Aggregation (BOA) and a squared-loss criterion.

We also investigated a dynamic expert-selection strategy as an alternative to weighted aggregation.

## Empirical Analysis

The experiments examine three main aspects of adaptive prediction:

- **Calibration:** empirical miscoverage relative to the target level.
- **Efficiency:** normalized prediction interval width.
- **Adaptability:** sensitivity to different adaptation rates and changing market conditions.

The analysis highlights the challenges of balancing these objectives when applying adaptive prediction methods to financial time series.

## Repository Structure

| File | Description |
| --- | --- |
| `Part1_ACI_Theory.pdf` | Theoretical background, volatility model selection and ACI experiments. |
| `Part2_ACI_AgACI_Implementation.pdf` | AgACI-inspired online aggregation and dynamic expert selection. |
| `Project_Presentation.pdf` | Summary of the methodology and empirical analysis. |
| `PROJECT_OVERVIEW.md` | Additional project documentation. |

## Tools and Libraries

- **R** — Statistical analysis and numerical implementation.
- **R Markdown** — Research documentation.
- **quantmod** — Financial data acquisition and processing.
- **rugarch** — GARCH modelling and forecasting.
- **opera** — Online prediction and expert aggregation.
- **FinTS and forecast** — Financial time series analysis and statistical testing.

## References

- Gibbs, I. and Candès, E. (2021). *Adaptive Conformal Inference Under Distribution Shift.*
- Zaffran, M. et al. (2022). *Adaptive Conformal Predictions for Time Series.*

## Contributors

- Elisa Battista
- Simone Cuonzo
- Lorenzo Di Giannantonio

## Academic Context

**Course:** Time Series and Financial Time Series  
**Programme:** MSc Financial Risk and Data Analysis  
**Institution:** Sapienza University of Rome  
**Completed:** January 2025

This repository preserves the original group coursework. The empirical analysis is exploratory, and the proposed aggregation procedures require further validation.
