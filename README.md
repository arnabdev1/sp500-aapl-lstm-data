# AAPL Daily Price Data (S&P 500 subset)

Single-ticker extract hosted for a university machine learning project, so that the code
can fetch its data at runtime without requiring a Kaggle account or API key.

## Contents

`AAPL_data.csv` — 1,259 daily records for Apple Inc. (AAPL).

| Field | Description |
|---|---|
| `date` | Trading date, `YYYY-MM-DD` |
| `open` | Opening price (USD) |
| `high` | Session high (USD) |
| `low` | Session low (USD) |
| `close` | Closing price (USD) |
| `volume` | Shares traded |
| `Name` | Ticker symbol (always `AAPL`) |

Date range: **2013-02-08 to 2018-02-07** (five years of trading days).

## Source and attribution

This is not original data. It is an unmodified single-ticker extract from the
"S&P 500 stock data" dataset compiled by Cam Nugent:

- Kaggle dataset: https://www.kaggle.com/datasets/camnugent/sandp500
- Author's repository: https://github.com/CNuge/kaggle-code/tree/master/stock_data

The full dataset contains roughly 619,000 daily records across 505 S&P 500 constituent
tickers. Only the AAPL rows are reproduced here. No values have been altered; the file is
byte-for-byte the `AAPL_data.csv` contained in the author's `individual_stocks_5yr.zip`.

Underlying price data is factual public market information. Credit for compiling and
publishing the collection belongs to the original author linked above.

## Usage

Fetch directly over HTTPS, no authentication required:

```
https://raw.githubusercontent.com/arnabdev1/sp500-aapl-lstm-data/main/AAPL_data.csv
```

## Why this repository exists

The Kaggle download requires an account and an API key, which would prevent a grader from
simply running the project code. Re-hosting the single required file here keeps the
project reproducible by anyone with an internet connection.
