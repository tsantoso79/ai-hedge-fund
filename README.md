# AI Hedge Fund

This is a proof of concept for an AI-powered hedge fund.  The goal of this project is to explore the use of AI to make trading decisions.  This project is for **educational** purposes only and is not intended for real trading or investment.

This project simulates how a group of analysts might make portfolio decisions for selected stocks. The analysts examine the available company and market data. A risk step checks position limits, and a portfolio manager turns the signals into proposed actions and quantities.

[Code guide](#code-guide) · [How to Install](#how-to-install) · [How to Run](#how-to-run)

```mermaid
flowchart TD
    A["Tickers and historical data"]
    B["Analyst signals"]
    C{"Position limits"}
    D["Proposed portfolio actions"]
    E["Inspect one decision"]
    F["Simulate trades over time"]
    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
    class A,D input
    classDef check fill:#FEF3C7,stroke:#B45309,color:#451A03
    class C check
    classDef action fill:#D1FAE5,stroke:#047857,color:#022C22
    class E action
    classDef paper fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    class B,F paper
```

| Question | Which workflow answers it? |
| --- | --- |
| Why did the model suggest a position? | [Analysis](src/main.py) returns the proposed decisions and the analyst signals that informed them. |
| What would those decisions have done over time? | [Backtesting](src/backtesting/engine.py) applies simulated trades to a portfolio and compares performance with SPY. |

These workflows produce recommendations and simulated holdings. They do not route orders to a brokerage account.

## Windows launcher setup

Two different scripts are named `run.bat`. Choose the directory first.

- **Browser app.** Start in `app`, where [run.bat](app/run.bat) expects `backend`, `frontend` and a parent `.env`. Check Python, Poetry, Node and npm. If Poetry moved, adjust its discovery block or the local PATH. Keep API keys in private configuration. Check backend port 8000 and frontend port 5173 together with the browser URL. The script can install dependencies and its shutdown routine targets all Node and Uvicorn processes by name. Review that cleanup before using it on a shared development machine.
- **Docker.** [docker/run.bat](docker/run.bat) currently falls through to `:show_help` and reaches `goto :eof` before `:parse_args`. Moving the file will not repair that control flow. A fix needs to route normal startup to argument parsing while retaining explicit help. Validate help, invalid input and an isolated Compose configuration before relying on it.

If a desktop shortcut is used, set its **Start in** folder to the chosen script directory. The application script relies on relative paths.

## Code guide

[Source snapshot · main · 06602cb0](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4) · 263 tracked files

<details>
<summary><strong>From analyst signals to simulated portfolios</strong></summary>

The optional browser interface uses FastAPI, React, TypeScript and Vite. [`pyproject.toml`](https://github.com/tsantoso79/ai-hedge-fund/blob/06602cb0798841dca8ff8336d59e2057b87c1ec4/pyproject.toml) defines the Python and Poetry dependencies and the backtester command.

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

</details>

<details>
<summary><strong>File map by directory</strong></summary>

The links above point to the code revisions discussed. This index groups the default branch snapshot by top-level directory. Select a directory to inspect its contents.

- [`app/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/app) · 166 files (73 .tsx, 37 .ts, 34 .py, 5 .json, 3 .md)
- [`src/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/src) · 57 files (55 .py, 2 .json)
- [`tests/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/tests) · 26 files (14 .py, 12 .json)
- [`root`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4) · 6 files (1 other, 1 .example, 1 .gitignore, 1 .md, 1 .lock)
- [`docker/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/docker) · 6 files (2 other, 1 .md, 1 .yml, 1 .bat, 1 .sh)
- [`.github/`](https://github.com/tsantoso79/ai-hedge-fund/tree/06602cb0798841dca8ff8336d59e2057b87c1ec4/.github) · 2 files (2 .md)

</details>

## Analyst agents

This system employs several agents working together:

1. Aswath Damodaran Agent - The Dean of Valuation, focuses on story, numbers, and disciplined valuation
2. Ben Graham Agent - The godfather of value investing, only buys hidden gems with a margin of safety
3. Bill Ackman Agent - An activist investor, takes bold positions and pushes for change
4. Cathie Wood Agent - The queen of growth investing, believes in the power of innovation and disruption
5. Charlie Munger Agent - Warren Buffett's partner, only buys wonderful businesses at fair prices
6. Michael Burry Agent - The Big Short contrarian who hunts for deep value
7. Mohnish Pabrai Agent - The Dhandho investor, who looks for doubles at low risk
8. Peter Lynch Agent - Practical investor who seeks "ten-baggers" in everyday businesses
9. Phil Fisher Agent - Meticulous growth investor who uses deep "scuttlebutt" research 
10. Rakesh Jhunjhunwala Agent - The Big Bull of India
11. Stanley Druckenmiller Agent - Macro legend who hunts for asymmetric opportunities with growth potential
12. Warren Buffett Agent - The oracle of Omaha, seeks wonderful companies at a fair price
13. Valuation Agent - Calculates the intrinsic value of a stock and generates trading signals
14. Sentiment Agent - Analyzes market sentiment and generates trading signals
15. Fundamentals Agent - Analyzes fundamental data and generates trading signals
16. Technicals Agent - Analyzes technical indicators and generates trading signals
17. Risk Manager - Calculates risk metrics and sets position limits
18. Portfolio Manager - Makes final trading decisions and generates orders

<img width="1042" alt="Screenshot 2025-03-22 at 6 19 07 PM" src="https://github.com/user-attachments/assets/cbae3dcf-b571-490d-b0ad-3f0f035ac0d4" />

Note: the system does not actually make any trades.

[![Twitter Follow](https://img.shields.io/twitter/follow/virattt?style=social)](https://twitter.com/virattt)

## Disclaimer

This project is for **educational and research purposes only**.

- Not intended for real trading or investment
- No investment advice or guarantees provided
- Creator assumes no liability for financial losses
- Consult a financial advisor for investment decisions
- Past performance does not indicate future results

By using this software, you agree to use it solely for learning purposes.

## Table of Contents
- [How to Install](#how-to-install)
- [How to Run](#how-to-run)
  - [⌨️ Command Line Interface](#️-command-line-interface)
  - [🖥️ Web Application](#️-web-application)
- [How to Contribute](#how-to-contribute)
- [Feature Requests](#feature-requests)
- [License](#license)

## How to Install

Before you can run the AI Hedge Fund, you'll need to install it and set up your API keys. These steps are common to both the full-stack web application and command line interface.

### 1. Clone the Repository

```bash
git clone https://github.com/virattt/ai-hedge-fund.git
cd ai-hedge-fund
```

### 2. Set up API keys

Create a `.env` file for your API keys:
```bash
# Create .env file for your API keys (in the root directory)
cp .env.example .env
```

Open and edit the `.env` file to add your API keys:
```bash
# For running LLMs hosted by openai (gpt-4o, gpt-4o-mini, etc.)
OPENAI_API_KEY=your-openai-api-key

# For getting financial data to power the hedge fund
FINANCIAL_DATASETS_API_KEY=your-financial-datasets-api-key
```

**Important**: You must set at least one LLM API key (e.g. `OPENAI_API_KEY`, `GROQ_API_KEY`, `ANTHROPIC_API_KEY`, or `DEEPSEEK_API_KEY`) for the hedge fund to work. 

**Financial Data**: Data for AAPL, GOOGL, MSFT, NVDA, and TSLA is free and does not require an API key. For any other ticker, you will need to set the `FINANCIAL_DATASETS_API_KEY` in the .env file.

## How to Run

### ⌨️ Command Line Interface

You can run the AI Hedge Fund directly via terminal. This approach offers more granular control and is useful for automation, scripting, and integration purposes.

<img width="992" alt="Screenshot 2025-01-06 at 5 50 17 PM" src="https://github.com/user-attachments/assets/e8ca04bf-9989-4a7d-a8b4-34e04666663b" />

#### Quick Start

1. Install Poetry (if not already installed):
```bash
curl -sSL https://install.python-poetry.org | python3 -
```

2. Install dependencies:
```bash
poetry install
```

#### Run the AI Hedge Fund
```bash
poetry run python src/main.py --ticker AAPL,MSFT,NVDA
```

You can also specify a `--ollama` flag to run the AI hedge fund using local LLMs.

```bash
poetry run python src/main.py --ticker AAPL,MSFT,NVDA --ollama
```

You can optionally specify the start and end dates to make decisions over a specific time period.

```bash
poetry run python src/main.py --ticker AAPL,MSFT,NVDA --start-date 2024-01-01 --end-date 2024-03-01
```

#### Run the Backtester
```bash
poetry run python src/backtester.py --ticker AAPL,MSFT,NVDA
```

**Example Output:**
<img width="941" alt="Screenshot 2025-01-06 at 5 47 52 PM" src="https://github.com/user-attachments/assets/00e794ea-8628-44e6-9a84-8f8a31ad3b47" />


Note: The `--ollama`, `--start-date`, and `--end-date` flags work for the backtester, as well!

### 🖥️ Web Application

The new way to run the AI Hedge Fund is through our web application that provides a user-friendly interface. This is recommended for users who prefer visual interfaces over command line tools.

Please see detailed instructions on how to install and run the web application [here](https://github.com/virattt/ai-hedge-fund/tree/main/app).

<img width="1721" alt="Screenshot 2025-06-28 at 6 41 03 PM" src="https://github.com/user-attachments/assets/b95ab696-c9f4-416c-9ad1-51feb1f5374b" />


## How to Contribute

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

**Important**: Please keep your pull requests small and focused.  This will make it easier to review and merge.

## Feature Requests

If you have a feature request, please open an [issue](https://github.com/virattt/ai-hedge-fund/issues) and make sure it is tagged with `enhancement`.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
