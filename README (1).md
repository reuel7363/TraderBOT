# STRIDDER OPUS 0.2 — Advanced Intelligence

A Python/Streamlit market-research dashboard for historical OHLC analysis, calibrated directional estimates, multi-timeframe filters, holdout simulations, and strict manual risk controls.

**Execution boundary:** STRIDDER OPUS is not a broker integration. It does not connect to Quotex, retrieve Quotex prices, log in to a broker, click order controls, or place trades. A review alert is informational and must be independently checked by the user. The live data adapter is a read-only Twelve Data REST client; external prices can differ from the broker's quotes, particularly on OTC products.

## Version 0.2 highlights

- Expanded technical feature set: EMA 9/21/50/100, RSI, stochastic oscillator, MACD, Bollinger bands, ATR, ADX, directional movement, relative volatility, candle anatomy, engulfing and pinbar patterns, support/resistance, breakouts, and candle streaks.
- Market regime labels: bull trend, bear trend, range, transition, high volatility, and warming up.
- 3× and 6× resampled timeframe confirmation; incomplete aggregate candles are excluded.
- Expanding-window walk-forward model predictions with horizon-sized purge gaps.
- Hybrid soft-voting probability model: regularized logistic regression plus a shallow random forest.
- Logistic probability calibration using out-of-fold forecasts; later chronological holdout diagnostics.
- Brier score/skill, log loss, AUC, ECE/MCE, reliability curve, and standardized feature coefficient diagnostics.
- Holdout payout simulation with signal count, win rate, expectancy, net units, and maximum drawdown. No compounding is used.
- Per-trade, daily and weekly loss controls; five-trade daily cap; two-loss stop; stake suggestions are floored to cents.
- SQLite journal for manually completed trades and deduplicated research signal events.
- Streamlit dashboard, Windows launcher, and Docker configuration.

## 1. Requirements

- Windows 10/11, macOS, or Linux
- Python 3.10–3.13 (Python 3.11 recommended)
- Internet connection only for package installation and an external API feed
- A Twelve Data API key for provider-based market data (optional)

## 2. Windows installation

1. Extract the project ZIP.
2. Open PowerShell in the extracted `stridder-opus` folder.
3. Run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e .
python -m streamlit run app.py
```

Or double-click `run_windows.bat` from the extracted folder. If PowerShell blocks activation, run the commands from `cmd.exe` using `.venv\Scripts\activate.bat` instead.

The dashboard normally opens at `http://localhost:8501`.

## 3. Web deployment

The same Streamlit application can run on a server or in Docker. For a desktop experience, `run_windows.bat` starts the local server and opens the dashboard in your browser; it is not a compiled standalone `.exe`. From the project folder:

```bash
docker build -t stridder-opus:0.2 .
docker volume create stridder-opus-data
docker run --rm -p 8501:8501 \
  -e TWELVEDATA_API_KEY="YOUR_KEY" \
  -e STRIDDER_DB_PATH=/data/stridder_opus.db \
  -v stridder-opus-data:/data \
  stridder-opus:0.2
```

For a hosted web deployment, use a trusted host, keep API keys in the host's secret manager, enable HTTPS, and do not commit `.env` or database files to a public repository. Set `STRIDDER_DB_PATH` to a persistent mounted volume; otherwise container-local journal data may be lost when the container is removed. A remote hosted instance is separate from the Windows-local SQLite database.

## 4. Configure market data

### Synthetic demo data

Use this to inspect the interface and test code paths. It is generated locally and is **not market data**. Demo data is blocked from creating live review alerts.

### Twelve Data REST feed

Choose `Twelve Data REST feed`, enter your API key in the sidebar, choose symbol/interval, and press `Fetch / refresh`. You may also set `TWELVEDATA_API_KEY` in a private `.env` file based on `.env.example`.

This is an on-demand REST refresh, not a guaranteed streaming connection. Provider entitlements, rate limits, exchange coverage and timestamps determine availability. STRIDDER OPUS checks candle freshness before displaying an eligible review alert.

### Historical CSV

Upload OHLCV data with a timestamp column (`datetime`, `timestamp`, `date`, or `time`) and columns `open`, `high`, `low`, `close`; `volume` is optional. All timestamps are normalized to UTC.

## 5. Model methodology

The target is whether the close after `horizon_bars` is greater than the current close. The last horizon rows are excluded because their future outcome is unknown. All engineered indicators use current and prior candles only. Support/resistance features are shifted so the current candle cannot define its own historical level.

The model uses a hybrid soft-voting ensemble: a regularized logistic model captures smoother relationships while a shallow random forest can capture limited nonlinear interactions. It uses an expanding-window chronological process. Calibration forecasts are generated on earlier validation blocks; a purge gap equal to the target horizon reduces overlapping-label leakage. A later holdout is kept apart from both fitting and calibration. A logistic calibration layer adjusts ensemble scores using the earlier out-of-fold predictions.

The model is allowed to pass the quality gate only when the holdout Brier score beats the training-prior baseline, the calibration error is within the configured threshold, and there are enough walk-forward validation observations. These tests reduce some forms of overfitting; they do not eliminate overfitting, market drift, data snooping, execution mismatch, or uncertainty.

The current forecast is refit on all labelled historical observations, then calibrated with the walk-forward calibrator. The metrics displayed are based on the separated chronological holdout, not on in-sample fit.

## 6. Multi-timeframe process

The dashboard builds 3× and 6× aggregates from the selected source candles. For example, a 1-minute base feed produces 3-minute and 6-minute context. The latest aggregate bucket is dropped so a possibly incomplete higher-timeframe candle cannot confirm a direction. A review alert requires at least one aligned higher timeframe and no opposing slower timeframe.

## 7. Risk controls

Defaults are 1% maximum account risk per trade, 2% daily loss limit, 5% weekly loss limit, no more than five recorded trades in a UTC day, and a stop after two consecutive recorded losses. The actual proposed stake is blocked if it exceeds the most restrictive budget or if the platform's stated minimum stake is larger than the calculated budget.

The binary-options stake is generally the full amount at risk. A $1 minimum stake on a $10 account is 10% exposure and cannot satisfy a 1% risk policy. The calculator deliberately blocks it; it does not silently raise the permitted risk.

Risk statistics rely on trades manually entered in the local journal. They are not linked to a broker balance and may be incomplete if trades are not recorded accurately.

## 8. Backtest interpretation

The holdout simulation applies the selected payout to directional estimates that clear a probability threshold. It is a model-probability diagnostic rather than a full replay of the live multi-timeframe and indicator review gate. It uses fixed one-unit stakes, does not compound, and excludes fees, latency, quote mismatches, payout changes, OTC differences, and other execution factors. A small number of qualifying observations is not persuasive evidence. Never treat synthetic demo outputs or a single holdout as a validated trading edge.

## 9. Run tests

```bash
pip install -e .
pytest -q
```

## 10. Project layout

```text
stridder-opus/
├── app.py
├── requirements.txt
├── pyproject.toml
├── Dockerfile
├── run_windows.bat
├── .env.example
├── src/stridder_opus/
│   ├── data.py
│   ├── indicators.py
│   ├── multitimeframe.py
│   ├── probability.py
│   ├── signals.py
│   ├── risk.py
│   └── journal.py
└── tests/
    └── test_core.py
```

## Responsible-use note

This is experimental analysis software, not financial advice and not a promise of returns. Binary options are high risk. Verify the laws, platform terms, data-provider permissions and withdrawal arrangements that apply to you. No Martingale, loss-chasing, automated broker control or order execution is included.
