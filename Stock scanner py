import json
import urllib.request
import pandas as pd

WATCHLIST = [
    "RELIANCE.NS",
    "TCS.NS",
    "HDFCBANK.NS",
    "INFY.NS",
    "KAYNES.NS",
]


def fetch_history(ticker, period="6mo"):
  url = f"https://query1.finance.yahoo.com/v8/finance/chart/{ticker}?range={period}&interval=1d"
  req = urllib.request.Request(
      url, headers={"User-Agent": "Mozilla/5.0 (Android; Mobile) AppleWebKit/537.36"}
  )
  try:
    with urllib.request.urlopen(req, timeout=10) as resp:
      data = json.loads(resp.read().decode())
    result = data["chart"]["result"][0]
    quotes = result["indicators"]["quote"][0]
    df = pd.DataFrame(
        {"close": quotes["close"], "volume": quotes["volume"]}
    ).dropna()
    return df
  except Exception:
    return pd.DataFrame()


def compute_indicators(df):
  df["sma20"] = df["close"].rolling(20).mean()
  df["sma50"] = df["close"].rolling(50).mean()
  df["vol_sma20"] = df["volume"].rolling(20).mean()

  delta = df["close"].diff()
  gain = delta.clip(lower=0)
  loss = -delta.clip(upper=0)
  avg_gain = gain.ewm(span=14, adjust=False).mean()
  avg_loss = loss.ewm(span=14, adjust=False).mean()
  rs = avg_gain / avg_loss.replace(0, float("nan"))
  df["rsi"] = 100 - (100 / (1 + rs))

  return df


def analyze_stock(ticker):
  df = fetch_history(ticker)
  if len(df) < 50:
    return "Not enough data"

  df = compute_indicators(df)
  c = df.iloc[-1]
  prev = df.iloc[-2]

  # ಕಂಡೀಷನ್ಸ್
  is_uptrend = c["sma20"] > c["sma50"]
  bullish_cross = (prev["sma20"] <= prev["sma50"]) and (c["sma20"] > c["sma50"])
  rsi_valid = 40 < c["rsi"] < 70
  volume_confirm = c["volume"] > c["vol_sma20"]

  if bullish_cross and rsi_valid and volume_confirm:
    target = round(c["close"] * 1.05, 2)
    stop_loss = round(c["close"] * 0.97, 2)
    return f"BUY | Target: {target} | SL: {stop_loss}"
  elif is_uptrend and rsi_valid:
    return "HOLD / RIDE"
  else:
    return "WAIT / NO SETUP"


def main():
  print("=== AI PRO TRADING SCANNER ===")
  for stock in WATCHLIST:
    res = analyze_stock(stock)
    print(f"{stock}: {res}")


if __name__ == "__main__":
  main()
