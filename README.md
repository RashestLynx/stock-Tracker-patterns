# Stock Tracker patterns

The data behind the [Stock Tracker app](https://github.com/RashestLynx/stock-tracker): chart patterns, stock grades and sports ratings, worked out by GitHub every night. For information only, not financial or betting advice.

## Download and use

Most people only need the [app](https://github.com/RashestLynx/stock-tracker#download), which loads these files by itself. The newest results are:

| File | What is in it |
|---|---|
| [patterns.json.gz](https://github.com/RashestLynx/stock-Tracker-patterns/releases/download/latest/patterns.json.gz) | Today's patterns for each stock, and how each pattern did in the past |
| [grades.json.gz](https://github.com/RashestLynx/stock-Tracker-patterns/releases/download/latest/grades.json.gz) | Grades from A+ to F for growth, income and wealth |
| [sports.json.gz](https://github.com/RashestLynx/stock-Tracker-patterns/releases/download/latest/sports.json.gz) | Team and fighter ratings, and how accurate they were |

They are JSON files packed with gzip. 7-Zip opens them on Windows.

## Stock patterns

A nightly scan of every liquid U.S. stock (price at least $3, at least $2M traded a day) for about 70 patterns:

- **Candlesticks**: hammer, engulfing, morning/evening star, doji, three soldiers/crows, harami, and more.
- **Chart shapes**: double/triple tops and bottoms, head and shoulders, triangles, wedges, flags, cup and handle, channel and range breakouts.
- **Indicators**: golden/death cross, MACD, RSI levels and divergences, stochastic, Bollinger squeeze, ADX, OBV divergence, 52-week highs/lows, volume spikes, gaps.
- **Smart money**: insider purchases from SEC Form 4 filings (clusters, big buys, CEO/CFO buys) and Congress members' disclosed purchases.

For each price pattern, the scan also keeps a **track record**: every time it showed up across all stocks over the last two years, how the stock did over the next 20 trading days compared with the S&P 500 (SPY). Past results don't guarantee future ones.

## Stock grades

Every stock gets a grade for **growth**, **income** and **wealth** (steady, low-debt companies). A learned model is tested only on months it had not seen, and the results show how the grades did afterwards. There is also a test of how selling covered calls would have done on each stock.

## Sports ratings

Elo ratings for the NFL, NBA, NHL, MLB, college football and basketball, Premier League, MLS and UFC, with rest, form, weather and fight factors. They are tested on past seasons the model had not seen and, where there are odds, compared with the bookmakers.

## Run your own copy

Fork the repo, add these secrets under Settings → Secrets and variables → Actions, then run **Nightly pattern scan** from the Actions tab. After that, **Nightly sports ratings** can add its file to the same release.

- Secret `MASSIVE_KEY` (required): a Massive (formerly Polygon) API key.
- Secret `BARGO_KEY` (optional): more Congress trades.

The first run downloads two years of prices (about 100 minutes on the free plan); after that each night adds one day.

## Files

- `patterns.py`: the pattern detectors.
- `scan.py`: downloads prices, runs the detectors, computes track records, writes the results.
- `smart_money.py`: insider and Congress purchases.
- `history.py`: ten years of daily prices from Nasdaq.
- `grades.py`, `model.py`: the stock grades and the model that learns from history.
- `covered.py`: the covered call test.
- `sports.py`, `matchup.py`, `ufc.py`: sports ratings, matchups and weather, and UFC fights.
- `tests/`: offline tests for all of it, on made-up data.
- `.github/workflows/`: the nightly runs.
