# Calibration and Pricing of Athena Autocalls

## Heston-model calibration with FFT and Monte Carlo

This project develops an end-to-end framework for calibrating the Heston stochastic-volatility model and pricing an Athena autocall. The workflow connects market calibration, yield-curve construction, path-dependent valuation, and sensitivity analysis in a single Python implementation.

> Group project completed for *Introduction to the Mathematics of Finance* at Columbia University, Fall 2025.

## Market motivation

Athena autocalls combine periodic observation dates, early-redemption features, coupons, and downside barriers. Their value depends on the full path of the underlying asset, making them more complex than standard European options. The Heston model provides a market-aware framework by allowing volatility to evolve stochastically and remain correlated with the underlying.

## Methodology

The project:

1. Bootstraps a SOFR OIS zero curve for discounting.
2. Uses SPX option-chain data to calibrate the Heston parameters.
3. Prices vanilla options through a Lewis-formula FFT implementation.
4. Combines differential evolution with L-BFGS-B to minimize calibration RMSE.
5. Simulates correlated price and variance paths under Heston dynamics.
6. Prices the autocall through Monte Carlo and evaluates sensitivities and expected life.

The implementation uses full-truncation Euler simulation and Numba acceleration to make the path-dependent pricing step more efficient.

## Model parameters

The calibrated Heston model estimates:

- `kappa` — variance mean-reversion speed
- `theta` — long-run variance
- `sigma` — volatility of variance
- `rho` — price/variance correlation
- `v0` — initial variance

## Repository structure

All project files are in [`options calibration Submission`](./options%20calibration%20Submission):

- `main.ipynb` — data preparation, calibration, pricing, and visualizations
- `heston_pricer.py` — curve, calibration, Monte Carlo, payoff, and sensitivity logic
- `calibration_data_December_03_2025.xlsx` — cleaned SPX option data
- `Term Sheet.pdf` — reference product structure
- `Calibration and Pricing of Athena Autocalls...pdf` — full project report
- `Autocall Project Final-Submission.pptx` — presentation

## Running the project

Use Python 3 with:

```bash
pip install numpy pandas scipy matplotlib yfinance numba openpyxl
```

Keep `main.ipynb`, `heston_pricer.py`, and the calibration workbook in the same directory. Open the notebook in Jupyter or Google Colab and run the cells in order.

## Skills demonstrated

`Python` · `Heston model` · `FFT calibration` · `Monte Carlo` · `SOFR curve construction` · `Structured products` · `Greeks`

## Limitations and next steps

The framework relies on discretized simulation, finite calibration data, and modeling assumptions for rates and dividends. Natural extensions include alternative variance schemes, variance reduction, out-of-sample calibration tests, and benchmarking against market quotes or a local-volatility model.

