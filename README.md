# Canvas Candlestick Chart

A trading chart drawn from scratch on HTML Canvas — no chart libraries.

- Loads real bar data (OHLC + volume) from an API
- Draws candles, price/time axes, grid and labels
- Drag to scroll, mouse wheel to zoom
- Only visible bars are rendered, so it stays fast on large data sets

Code is split into small renderer classes: `ChartRenderer`, `BarRenderer`, `AxesRenderer`, `GridRenderer`, `LabelRenderer`, plus `DataLoader` and `MouseHandler`.

**Stack:** React, TypeScript, Canvas 2D API

## Run

```bash
npm install
npm start
```
