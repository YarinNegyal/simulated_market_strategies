# Simulated Market Strategies

A Python Monte Carlo study of momentum and mean-reversion trading strategies in synthetic markets with autocorrelated log returns.

## Research question

How does return autocorrelation affect the risk-adjusted performance of simple directional trading strategies after transaction costs?

## Model

The simulation uses an AR(1) process for log returns:

$$r_t = \mu + \alpha r_{t-1} + \sigma Z_t, \qquad Z_t \sim N(0,1).$$

Prices evolve as $S_t=S_{t-1}e^{r_t}$. Positive autocorrelation encourages return persistence; negative autocorrelation encourages return reversal (not necessarily price-level mean reversion). At zero autocorrelation, log returns are independent under this model.

## Strategies and methodology

- **Buy and hold:** maintain long exposure.
- **Momentum:** take a long or short position based on the sign of the previous period's simple return.
- **Mean reversion:** take the opposite position.
- Active strategies pay 0.1% of wealth whenever their position changes, including initial entry.
- Each trial evaluates all three strategies on the same simulated path of 1,000 steps.
- Compare final wealth, mean return, volatility, maximum drawdown and per-period Sharpe ratio (assuming a zero risk-free rate).
- Run 500 trials per regime at alpha = -0.3, 0 and 0.3, plus 200 trials at each of 21 autocorrelation settings from -0.5 to 0.5.

Monte Carlo averaging reduces sampling uncertainty rather than eliminating randomness.

## Results

![Mean Sharpe ratio versus autocorrelation](sharpe_vs_alpha.png)

The original experiment illustrates how momentum and contrarian strategies benefit from different autocorrelation regimes. Around zero autocorrelation, directional signals have little predictive information in this model, and transaction costs can erode performance.

![Example strategy wealth paths](wealth_comparison.png)

## Running the notebook

Clone the repository and install dependencies in a Python environment:

```bash
git clone https://github.com/YarinNegyal/simulated_market_strategies.git
cd simulated_market_strategies
python -m pip install -r requirements.txt
jupyter notebook notebooks_market_simulation.ipynb
```

Select a standard Python kernel and run the notebook from top to bottom. The original notebook contains a legacy mamba installation command; skip or remove that line if dependencies are already installed. Generated plots are saved in an images directory. Existing example plots are included in the repository.

## Limitations

- Synthetic prices are not evidence of profitability in real markets.
- The model assumes constant parameters and Gaussian innovations; it excludes liquidity constraints, market impact and financing costs.
- The cost model charges a fixed amount per position change rather than modelling turnover precisely.
- Active strategies begin after the first observed return; buy and hold begins immediately.
- The original notebook does not fix a random seed, so numerical results vary between runs.

## Author

Yarin Negyal — Mathematics undergraduate at the University of Warwick.
