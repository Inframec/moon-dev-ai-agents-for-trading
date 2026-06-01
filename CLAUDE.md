# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Moon Dev's "AI Agents for Trading" is an **experimental research project** exploring whether LLM-driven agents can run quant trading/investing workflows (primarily on Solana). It is explicitly *not* a profitable, plug-and-play trading system — out-of-the-box code is not expected to make money, and live trading executes real on-chain transactions with real funds. Treat anything that places, sizes, or closes positions as financially destructive and confirm intent before running it.

## Setup & Running

```bash
pip install -r requirements.txt          # install deps
cp ".env example" .env                    # then fill in API keys (see below)
python src/main.py                        # run the orchestrator (the documented entry point)
python src/agents/whale_agent.py          # run a single agent standalone
```

There is **no test suite, linter, or build step** configured in this repo — `requirements.txt` is the only dependency manifest, and validation is done by running agents directly and watching their console output.

### Required environment variables (`.env`)
Loaded via `python-dotenv` and read with `os.getenv(...)`. Key ones: `ANTHROPIC_KEY` (Claude), `OPENAI_KEY`, `BIRDEYE_API_KEY` (market data — `nice_funcs` raises on startup if missing), `RPC_ENDPOINT` (Helius/Solana RPC), `SOLANA_PRIVATE_KEY` (base58, used to sign live swaps), `MOONDEV_API_KEY`, `COINGECKO_API_KEY`, Twitter creds, and `GOOGLE_APPLICATION_CREDENTIALS` (speech for the focus agent).

## Architecture

The system is a collection of independent **agents** orchestrated on a polling loop. Understanding three layers explains most of the codebase:

1. **`src/main.py` — orchestrator.** Holds an `ACTIVE_AGENTS` dict of on/off toggles, instantiates the enabled agent classes, then loops forever: each cycle runs every active agent in sequence and sleeps `SLEEP_BETWEEN_RUNS_MINUTES`. Exceptions in a cycle are caught and logged so the loop keeps running. Note `main.py` imports config as `from config import *` (not `from src.config`), so it expects to run with `src/` resolvable on the path — it appends the project root to `sys.path` at import time.

2. **`src/agents/*.py` — the agents.** Each agent is a self-contained class (most extend `BaseAgent` in `base_agent.py`, which only mandates a `run()` method). Every agent file also has its own `if __name__ == "__main__"` block, so agents can run either through the orchestrator or standalone — standalone is how several are actually used (e.g. `whale_agent`, `sentiment_agent`, `focus_agent`, `listingarb_agent`, `coingecko_agent`). LLM agents construct their own `anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_KEY"))` client and read model/params from config (`AI_MODEL`, `AI_MAX_TOKENS`, `AI_TEMPERATURE`). Prompts are defined as module-level string constants at the top of each agent file.

3. **`src/config.py` — global config.** A flat file of module-level constants (`from src.config import *` is the standard import everywhere). Controls monitored tokens, position sizing, risk limits, timeframes, and AI model selection. Behavior is tuned by editing these constants, not via CLI flags. Important guards: `EXCLUDED_TOKENS` (USDC + SOL — never traded or closed) and the risk limits (`MAX_LOSS_USD`/`MAX_GAIN_USD` or percentage variants gated by `USE_PERCENTAGE`, plus `MINIMUM_BALANCE_USD`).

### Shared trading layer — `src/nice_funcs.py`
A large utility module (imported as `import src.nice_funcs as n`) that all trading agents call into. It wraps the **Birdeye API** (`BASE_URL = https://public-api.birdeye.so/defi`) for token data/OHLCV and implements the actual **Solana execution**: `market_buy`/`market_sell` (Jupiter swaps signed with `SOLANA_PRIVATE_KEY`), position helpers (`get_position`, `get_token_balance_usd`, `pnl_close`), entry strategies (`ai_entry`, `elegant_entry`, `breakout_entry`), and exit/kill helpers (`chunk_kill`, `kill_switch`, `close_all_positions`). It manages a `temp_data/` scratch dir and registers an `atexit` cleanup. **Any change here affects every agent and can move real money.**

### Data layer — `src/agents/api.py`
`MoonDevAPI` fetches hosted datasets (liquidations, funding, open interest, copybot data, new launches) from Moon Dev's API and caches them as CSVs under `src/agents/api_data/` (gitignored).

### Strategies — `src/strategies/`
Pluggable signal generators. All inherit `BaseStrategy` (`base_strategy.py`) and implement `generate_signals()` returning `{'token', 'signal' (0-1), 'direction' ('BUY'|'SELL'|'NEUTRAL'), 'metadata'}`. The strategy agent collects these signals and an LLM has final say before execution (gated by `STRATEGY_MIN_CONFIDENCE`). Drop new strategies in `src/strategies/custom/`.

## Conventions

- **Emoji + colored console output everywhere.** All user-facing logging uses `termcolor`'s `cprint`/`colored` and `print` with emoji (🌙 🚀 🤖 ✅ ❌). New code should match this house style.
- **Defensive loops.** Agents wrap cycles in try/except, log the error, and continue rather than crash — preserve this so the long-running orchestrator stays up.
- **Config-driven, not flag-driven.** Prefer adding/reading a constant in `src/config.py` over introducing CLI arguments.
- **Adding an agent:** create `src/agents/<name>_agent.py` with a class (extend `BaseAgent`), add a toggle to `ACTIVE_AGENTS` and wire it into the loop in `src/main.py`, and give it a standalone `__main__` block.

## Gotchas

- **Some imports point at gitignored/uncommitted modules.** `src/data/` (notably `src.data.ohlcv_collector`, imported by `trading_agent.py`, `copybot_agent.py`, `strategy_agent.py`) is gitignored and not present in a fresh clone, so those agents won't import until that module exists locally. `src/ezbot.py` imports `..core.config` / `..core.utils`, which also don't exist in this tree — treat it as stale/standalone, not part of the live path.
- **Private strategies are intentionally untracked.** `src/strategies/custom/private_*.py`, `secret_*.py`, and `dev_*.py` are gitignored — don't expect them in the repo and don't commit secrets-bearing strategies under other names.
- **Real-money paths.** Anything calling `nice_funcs` swap/entry/exit functions or running `risk_agent`/`trading_agent`/`copybot_agent` with funded keys executes live trades. The repo's own README stresses there are no profitability guarantees.
- **Secrets:** never commit `.env`, `dontshare.py`, or keys; `.gitignore` already covers these plus `temp_data/`, `ohlcv_data/`, and `trading_history/`.
