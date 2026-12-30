# ai-hedge-fund · Code and pull request guide

[Source snapshot · main · 06602cb0](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4) · 263 tracked files · [File map](#file-map) · [Pull requests](#pull-requests)

## From analyst signals to simulated portfolios

The application combines analyst models into proposed portfolio decisions. A historical engine evaluates the resulting decisions in simulation. The optional browser interface uses FastAPI, React, TypeScript and Vite. [`pyproject.toml`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/pyproject.toml) defines the Python and Poetry dependencies and the backtester command.

### Analysis and historical evaluation

1. [`src/main.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/main.py) constructs the LangGraph workflow. [`src/utils/analysts.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/utils/analysts.py) supplies analyst nodes. Their signals feed [`src/agents/risk_manager.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/agents/risk_manager.py) and [`src/agents/portfolio_manager.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/agents/portfolio_manager.py). The result contains parsed decisions and analyst signals. Providers may make network requests and incur charges.
2. [`src/backtesting/cli.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/cli.py) is the Poetry entry point. [`src/backtester.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtester.py) also uses [`src/backtesting/engine.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/engine.py). The engine preloads data, steps through business dates, requests decisions and applies simulated trades to the portfolio.
3. [`src/backtesting/trader.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/trader.py), [`src/backtesting/portfolio.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/portfolio.py), [`src/backtesting/valuation.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/valuation.py) and [`src/backtesting/metrics.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/src/backtesting/metrics.py) separate execution, position accounting, valuation and performance calculations. SPY provides a comparison benchmark.

### Browser application and Windows launchers

[`app/backend/main.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/app/backend/main.py) initializes database tables and checks Ollama availability at startup. [`app/backend/routes/hedge_fund.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/app/backend/routes/hedge_fund.py) streams analysis and backtest events. [`app/frontend/package.json`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/app/frontend/package.json) defines development, build and lint tasks.

- [`app/run.bat`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/app/run.bat) checks dependencies, can install packages, starts services on ports 8000 and 5173 and opens a browser. Cleanup targets Node and Uvicorn processes by image name. That can terminate unrelated applications. A safer design would track only processes started by this launcher.
- [`docker/run.bat`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/docker/run.bat) reaches its help label and exits before the normal argument parser. Review control flow before assuming the advertised operations work.

### Reviewing a change

[`tests/backtesting/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/tests/backtesting/) covers accounting, execution, metrics, valuation and long and short simulations. [`tests/test_api_rate_limiting.py`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/tests/test_api_rate_limiting.py) uses mocked calls to check retries. Isolate provider keys and database state when testing the UI. Check input dates, price coverage and the chosen benchmark before interpreting a simulation.

## File map

The links above point to the code revisions discussed. This index groups the default branch snapshot by top-level directory. Select a directory to inspect its contents.

- [`app/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/app) · 166 files (73 .tsx, 37 .ts, 34 .py, 5 .json, 3 .md)
- [`src/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/src) · 57 files (55 .py, 2 .json)
- [`tests/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/tests) · 26 files (14 .py, 12 .json)
- [`root`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4) · 6 files (1 other, 1 .example, 1 .gitignore, 1 .md, 1 .lock)
- [`docker/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/docker) · 6 files (2 other, 1 .md, 1 .yml, 1 .bat, 1 .sh)
- [`.github/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/.github) · 2 files (2 .md)

## Pull requests

GitHub returned no pull requests targeting this repository as of 30 December 2026. Direct commits and branches can still contain work. This inventory covers this repository only.

---

This guide describes the reviewed source and GitHub history. It does not certify a running deployment or a passing test suite.
