# Blogger publication sheet

Use this when publishing the tool on **usatonlinetools.com** (Blogger blog ID
`7485958539092293006`).

## Post settings

| Field | Value |
| --- | --- |
| Title | XAUUSD Price Predictor - Live Gold Technical Analysis and Trade Plan |
| Permalink | `xauusd-price-predictor` |
| Labels | `Forex Trading Tools` |
| Search description | Live XAUUSD spot gold price with RSI, MACD, EMA, pivots, Fibonacci, a technical signal and a risk-managed trade plan. For educational purposes only. |

## Body

1. Create a new post.
2. Switch the editor to **HTML view**.
3. Paste the complete contents of `blogger-fragment.html`.
4. Do not switch back to Compose view before publishing; Compose can rewrite the
   markup.
5. Publish.

The fragment is pure ASCII, has one scoped `<style>` block, one `#xau-tool`
wrapper and one `<script>` block. All CSS is scoped under `#xau-tool`, and the
host theme's button and heading rules are explicitly overridden.

## Alternative: iframe embed

If the Blogger editor strips the script, embed the GitHub Pages build instead:

```html
<iframe
  src="https://nation99.github.io/xauusd-price-predictor/"
  title="XAUUSD Price Predictor"
  style="width:100%;height:2400px;border:0;border-radius:18px;background:#070b11"
  loading="lazy"></iframe>
```

A fixed height is required because the iframe is cross-origin. The standalone
page is responsive down to 320 px.

## After publishing

Open the live post and confirm:

- The header price is numeric and the status reads "Live - Dukascopy bid" (or
  "Market closed / delayed" outside market hours).
- The timeframe buttons switch between 15m, 1H, 4H and 1D.
- The verdict card says "Technical analysis signal" and shows a confidence
  percentage.
- The trade plan shows entry, stop loss and TP1-TP3 with R:R.
- The disclaimer is present word for word.
- There is no horizontal scrolling at 320 px and 375 px.
