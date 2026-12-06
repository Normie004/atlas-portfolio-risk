# Atlas Portfolio Risk

Atlas tracks a portfolio in Canadian dollars. With a mix of CAD and USD holdings, you can see how much of a change in value comes from the exchange rate. There’s also a trade blotter for checking whether the reported positions and cash agree with the trades that went through.

The sample holdings and prices are synthetic. The backend is FastAPI and the dashboard uses React and TypeScript. Trades stay inside the simulation.

## Run locally

Use Python 3.11+ and Node 20.19+ or 22.12+. From the repo root:

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

In another terminal, run `cd frontend`, `npm install` and `npm run dev` from the repo root. Open http://127.0.0.1:5173 for the dashboard or http://127.0.0.1:8000/docs for the API. Run `python -m pytest -q` from the backend with the virtual environment active.

## Holdings and trades

Use `data/sample_portfolio.csv` as the template. Its columns are `symbol,name,asset_class,currency,quantity,price`. Classes are Equity, Bond, ETF and Cash. Holdings must have nonnegative quantities and prices, use CAD or USD, and have a positive total portfolio value.

The overview starts with a sample rate of 1.37 CAD per USD. You can change it or load a published Bank of Canada rate. For a USD equity, the scenario calculation applies the equity shock to the share price and the FX shock to the conversion rate. USD cash changes with the exchange rate too.

In the reconciliation sample, six trade instructions include a duplicate ID, an oversell and a purchase with insufficient cash. Run reconciliation to see the rejected trades and the differences in the reported balances. Change the reported AAPL position or USD cash and run it again. **Match calculated** clears the balance differences while preserving the rejected instructions.

## Price and currency history

The FX monitor uses the Bank of Canada’s `FXUSDCAD` series. It holds quantities and native prices fixed to isolate currency movement. The chart shows the observation date, and the server caches published rates for 12 hours.

The historical price view also changes security prices. Start with the 65-day synthetic sample or upload a CSV with `date,symbol,currency,close`. Every non-cash holding needs at least five shared dates and prices in its quote currency. Atlas values fixed quantities in CAD and calculates price changes, realized volatility and drawdown. You can use a fixed exchange rate or published historical rates available on or before each price date. Dividends, trading costs and changes in holdings are outside that calculation.

For Alpha Vantage prices, copy `backend/.env.example` to `backend/.env`, add your own key and restart the backend. The adapter requests raw daily closes for AAPL, MSFT, BND and the Toronto listings of RY, SHOP and XBB. Each symbol uses a separate request. Provider errors are shown in the dashboard, and CSV import is available for other symbols or when a quota runs out.
