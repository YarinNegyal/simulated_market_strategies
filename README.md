# Simulated Market Strategies

A Monte Carlo simulation exploring how momentum and mean reversion trading strategies perform across different market regimes, modelled using an autocorrelated stochastic process. 


## Main ideas explored

- Autocorrelated stochastic processes and market memory
- How $\alpha$ controls momentum vs mean reversion behaviour
- Strategy backtesting with transaction costs
- Monte Carlo averaging to remove randomness from results
- Sharpe ratio as a measure of risk-adjusted performance


## The Model

Prices are simulated using an autocorrelated stochastic process:

$$r_t = \mu + \alpha r_{t-1} + \sigma Z_t$$

where $Z_t$ is standard Gaussian noise. The parameter $\alpha$ controls 
the structure of the market:

- **α > 0** — momentum market: trends tend to persist
- **α < 0** — mean-reverting market: prices tend to reverse
- **α = 0** — random walk: no memory between returns

## Strategies

Three trading strategies are tested:

- **Buy and Hold** — invest at the start and never trade
- **Momentum** — if yesterday's return was positive, go long; if negative, go short
- **Mean Reversion** — the opposite: always bet against yesterday's direction

A small transaction cost of 0.1% is applied each time an active strategy 
changes position.

## Experiments

- Single market simulation with price path and return visualisation
- Strategy wealth comparison on a single simulated market
- Monte Carlo simulation across 500 trials per alpha value
- Sharpe ratio swept across alpha values from -0.5 to 0.5

## Key Result

![Sharpe vs Alpha](sharpe_vs_alpha.png)

The plot shows a clear crossing pattern. Momentum outperforms in trending 
markets (α > 0), mean reversion outperforms in reverting markets (α < 0), 
and neither active strategy has a meaningful edge over buy and hold when 
α = 0. This confirms that a strategy can only outperform if it correctly 
identifies the structure of the market it is trading in.

## Tools

- Python
- NumPy
- Matplotlib
- Pandas

## Author

Yarin Negal — first year Mathematics student at the University of Warwick, 
interested in quantitative finance and stochastic processes.
