# Economic Stress Index (ESI) — v5.2

A research-grade Composite Economic Stress Index implementing the methodology
used by the Federal Reserve (Chicago Fed NFCI), KC Fed (KCFSI), and IMF (GFSR).

## Quick Start

```bash
pip install fredapi numpy pandas scipy scikit-learn matplotlib seaborn statsmodels requests
# Add your FRED API key to config.py: FRED_API_KEY = "your_key"
python run_pipeline.py            # all 14 steps
python run_pipeline.py 1 2 3 4 5  # US-only core (steps 1-10)
```

## Architecture (14-step pipeline)

```
Steps 1-4:   Data layer
  1. Download FRED (21 series incl. building permits, T10Y3M)
  2. Feature engineering (20 stress features, all signed: higher = more stress)
  3. Custom FSI (KCFSI-style rolling PCA of credit_spread + VIX + TED + yield_spread)
  4. Exploratory Data Analysis (5 charts, 2 tables)

Steps 5-8:   Index construction
  5. Engine Scoring: 5 engines, rolling 10Y z-score + 20Y percentile, L/C split
  6. ESI = mean(engines) + 0.5*std(engines)  [IMF GFSR aggregation]
  7. Dynamic Factor Model (Kalman Filter, 2 latent factors)
  8. Regime Detection (GMM, 6 regimes, 5 pure engines only)

Steps 9-10:  US validation
  9. ML Validation (3 models, expanding engines, DFM features, threshold optimization)
  10. Backtest (expanding engines 1996→present) + Crisis Autopsies

Steps 11-12: International panel
  11. OECD Download (7 countries, no API key, 45 recession episodes)
  12. Panel ML (Leave-One-Country-Out CV, honest OOS AUC ~0.68)

Steps 13-14: Advanced analysis
  13. Engine Momentum + Causal Transmission (Monetary→Financial→Real→Labour)
  14. Regime-Conditioned ML (separate model per recession type)
```

## The 5 Economic Engines

| Engine    | Variables                            | L/C split |
|-----------|--------------------------------------|-----------|
| Inflation | inflation_yoy, core_inflation_yoy, infl_exp | 1L, 2C |
| Labour    | unemployment_change, payroll_growth, jobless_claims_ma, building_permits | 2L, 2C |
| Financial | fsi (KCFSI), custom_fsi, credit_spread, vix_zscore, ted_spread | 3L, 2C |
| Monetary  | real_rate, yield_spread, yield_spread_3m, fed_funds_change | 3L, 1C |
| Real      | indpro_growth, retail_growth, m2_growth, building_permits_growth | 1L, 3C |

## ESI Formula

```
ESI = mean(engines) + 0.5 * std(engines)
```

`std` captures dispersion — high std means one engine extreme (isolated stress,
like 2022 inflation). Low std + high mean means systemic stress (2008 GFC).
Replaces the unstable `0.70*mean + 0.30*max` formula from v4.

## Key Design Decisions

| Decision | Alternative | Reason |
|----------|-------------|--------|
| Rolling 10Y z-score | Expanding window | Avoids 1970s regime contaminating 2022 readings |
| Equal weights within engine | Within-engine PCA | PCA unstable with 2-3 vars; NFCI uses equal weights |
| GMM on 5 pure engines only | Include derived ESI columns | Prevents clustering on index values instead of mechanisms |
| Expanding engines for ML/backtest | Rolling (shorter history) | 6 recessions from 1976 vs 2 from 2012 |
| Rolling engines for ESI display | Expanding | Regime-adjusted current context |
| LOCO CV (7 countries) | US-only CV | Honest OOS: model never sees the country it predicts |

## OECD Panel

7 countries, 45 recession episodes (vs 6 US-only in backtest window).
No API key required. Requires internet access (no VPN).

Countries: USA, GBR, DEU, CAN, JPN, FRA, AUS
Series: CLI, harmonised unemployment, CPI, industrial production, 3m rate, 10y yield
Recession dates: hard-coded from NBER, ONS, ESRI, C.D. Howe, INSEE, RBA, Bundesbank

## Outputs (30 figures, 11+ tables)

| Figures | Content |
|---------|---------|
| 01-05 | EDA |
| 08, 14 | Main ESI + annual heatmap |
| 10-12 | ML ROC, feature importance, early warning |
| 13 | Crisis autopsies |
| 15 | Custom FSI vs KCFSI validation |
| 16-18 | Engine panel, radar, heatmap |
| 19 | DFM latent factors |
| 20-21 | Regime timeline, profiles |
| 22-23 | Backtest OOS, calibration |
| 24 | Current state dashboard |
| 25 | ESI variant comparison (expanding/rolling/ML-weighted) |
| 26-27 | Panel LOCO ROC, country fingerprints |
| 28-29 | Engine momentum, transmission lags |
| 30 | Regime-conditioned ML |

## References
- Brave & Butters (2012) — Chicago Fed NFCI methodology
- KC Fed KCFSI: https://www.kansascityfed.org/research/kcfsi/
- IMF GFSR: https://www.imf.org/en/Publications/GFSR
- OECD SDMX API: https://sdmx.oecd.org/public/rest/data/
