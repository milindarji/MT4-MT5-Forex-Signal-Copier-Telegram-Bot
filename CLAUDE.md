# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file Python Telegram bot (`run.py`) that parses forex trade signals from Telegram messages and places orders on a MetaTrader 4/5 account via the MetaAPI cloud SDK. Deployed as a web service on Render (webhook mode). There is no test suite, linter config, or build step.

## Commands

```bash
pip install -r requirements.txt   # install deps
python run.py                     # run the bot (webhook mode)
```

All required env vars must be set before `run.py` is imported, because they are read at module load time: `API_KEY`, `ACCOUNT_ID`, `TOKEN`, `TELEGRAM_USER`, `APP_URL`, `RISK_FACTOR`. Missing `RISK_FACTOR` will raise `TypeError` on startup (it is cast with `float(...)`). `PORT` defaults to `8443`.

Note: `runtime.txt` pins Python 3.10.5, but the README instructs setting `PYTHON_VERSION=3.8.2` on Render. The dependency versions (e.g. `python-telegram-bot==13.13`, `metaapi-cloud-sdk==20.9.0`) are old and pinned — do not casually upgrade them; the v13 PTB API used here (`Updater`, `CallbackContext`, `Filters`, `use_context=True`) is incompatible with PTB v20+.

## Architecture

The bot runs via `updater.start_webhook(...)`; Telegram POSTs updates to `APP_URL + TOKEN`. All state lives in `context.user_data['trade']` — there is no database.

Flow is driven by a single `ConversationHandler` with three states (`CALCULATE`, `TRADE`, `DECISION`):

- `/trade` → `TRADE` state → user message → `PlaceTrade` → parse + connect + place order → END.
- `/calculate` → `CALCULATE` state → user message → `CalculateTrade` → parse + connect + show risk table → `DECISION` state → `/yes` routes to `PlaceTrade` (which reuses the already-parsed `context.user_data['trade']` and skips re-parsing), `/no` or `/cancel` → END.

`PlaceTrade` and `CalculateTrade` both call `asyncio.run(ConnectMetaTrader(...))` per invocation — a fresh `MetaApi` client, account deploy/wait, and RPC connect happens on every trade. This is slow (the UI messages warn "May take a while"); don't assume connection state is cached.

### Signal format (strict, line-based)

`ParseSignal` splits on newlines and does positional parsing — changing the line layout breaks it:

```
<ORDER_TYPE> <SYMBOL>   # e.g. "BUY GBPUSD", "SELL LIMIT EURUSD", "BUY STOP XAUUSD"
Entry <price|NOW>       # "NOW" only valid for plain Buy/Sell (market execution)
SL <price>
TP <price>
TP <price>              # optional second TP
```

Order-type detection matches case-insensitive substrings in line 0 in a specific order (`Buy Limit`/`Sell Limit`/`Buy Stop`/`Sell Stop` must be checked before plain `Buy`/`Sell`). The symbol is the last whitespace-separated token on line 0 and must be in the hardcoded `SYMBOLS` list in `run.py:40`; anything outside that list is silently rejected (empty dict → "Invalid Trade"). To support a new instrument, add it to `SYMBOLS` **and** add a pip-multiplier branch in `GetTradeInformation`.

### Pip / position-size math

`GetTradeInformation` picks a pip multiplier:
- `XAUUSD` → 0.1, `XAGUSD` → 0.001
- Otherwise, if `str(trade['Entry']).index('.') >= 2` (i.e. JPY-style prices with 3-digit integer part) → 0.01, else 0.0001.

Position size = `floor(((balance * RISK_FACTOR) / stopLossPips) / 10 * 100) / 100`. When two TPs are provided, the bot places **two separate orders**, each at `PositionSize / len(TP)` (half size), so the table's "Potential Loss" assumes both legs are stopped out.

### Authorization

Every user-facing command checks `update.effective_message.chat.username == TELEGRAM_USER` and rejects anyone else. `TELEGRAM_USER` is a single username string — this bot is single-user by design.
