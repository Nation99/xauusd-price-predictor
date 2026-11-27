# XAUUSD Price Predictor

A single-file, responsive technical-analysis dashboard for spot gold (XAU/USD).
It runs entirely in the browser: no build step, no framework, no backend, and no
API key for the default data source.

**Live demo:** https://nation99.github.io/xauusd-price-predictor/

## What it shows

- Live XAU/USD bid price, refreshed every 30 seconds with a visible countdown.
- 24-hour change and the last 1-minute bar time.
- Closed-candle charts for 15m, 1H, 4H and 1D, with EMA 20/50 and nearby
  support/resistance lines.
- RSI 14 (Wilder), MACD 12/26/9, EMA 20/50/200, SMA 50, ATR 14.
- Classic daily pivots (P, R1-R3, S1-S3) from the previous day's high, low and
  close.
- Swing high/low from the last 50 candles, plus Fibonacci retracements
  (23.6%, 38.2%, 50%, 61.8%, 78.6%) and extensions (127.2%, 161.8%).
- A "Technical analysis signal" verdict (Strong Buy, Buy, Neutral, Sell,
  Strong Sell) with a confidence percentage and plain-English reasons.
- A risk-managed trade plan with entry, stop loss, TP1-TP3, R:R and pip
  distances. Stops use 1.5x ATR or the nearest 50-candle swing, whichever is
  closer (minimum 0.5x ATR). TP1 is at least 1:1.5 R:R.
- Tick volume when the feed supplies it; otherwise volume is labelled
  "not available".

## Data source

The default feed is Dukascopy's public chart JSONP endpoint:

```
https://freeserv.dukascopy.com/2.0/index.php?path=chart/json3&instrument=XAU/USD&offer_side=B&interval=1HOUR&...
```

- No API key is required. `API_KEY` is intentionally empty and clearly labelled
  in the script.
- The feed returns real bid OHLC bars. Rows are sorted oldest-to-newest, and the
  current incomplete bar is dropped.
- Dukascopy volume is tick/feed volume; spot gold has no centralized volume.
- If the feed fails, the tool shows a clear error and keeps the last known
  values labelled **STALE DATA**. It never fabricates a price.
- The feed can be delayed or unavailable when the gold market is closed; the
  status line then reads "Market closed / delayed".

To use a key-based provider instead, replace `buildFeedUrl()` and `fetchSeries()`
in the script, and put the key in the single `API_KEY` constant.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Complete standalone page. Deploy this file as-is. |
| `blogger-fragment.html` | The same tool without `<!doctype>`, `<html>`, `<head>` or `<body>`, for pasting into a Blogger post's HTML view. |

## Deploy

### GitHub Pages

1. Push this folder to a public GitHub repository.
2. Open **Settings > Pages**.
3. Set **Source** to **Deploy from a branch**, branch **main**, folder **/ (root)**.
4. Save. The page is published at
   `https://<username>.github.io/<repository>/`.

No Jekyll configuration is needed; `.nojekyll` is included.

### Blogger

1. Create a new post and switch the editor to **HTML view**.
2. Paste the contents of `blogger-fragment.html`.
3. Publish. All CSS is scoped under `#xau-tool`, so the host theme is not
   affected.

The fragment includes the scoped styles, the tool markup and the script. It is
pure ASCII and uses HTML entities for typographic characters.

## Notes

- 1 pip is treated as 0.01 for XAU/USD display.
- Gold prices are rounded to 2 decimals.
- Indicator functions handle nulls and short series; EMA 200 is only calculated
  when enough closed candles exist.
- The chart uses a canvas and redraws on resize.
- The tool does not use popups, autoplay, cookies or local storage.

## Disclaimer

For educational purposes only. Not financial advice. Trading gold involves high risk. Predictions are based on technical indicators and are not guaranteed.
