# Bitcoin Pulse Board 4
A new, deliberately simple board for Kalshi-style 15-minute Bitcoin up/down rounds. **Paper only: no money, no orders, no keys, no accounts.**

* **Minute-by-minute pulse strip** (full width, 14 cells = minutes 1–14, the last minute is left out). Gray until a minute completes, then green (UP call) or red (DOWN call).
* Every minute the board makes one paper call with a one-line plain-language reason taken from its own indicator readings (`indicators.js`).
* **Final call at 12:30** (moved from 14:30 so there is time to act on it).
* **Hit rate per minute**, with sample size `n`, shown as "collecting" until a minute has 20 rounds. It is computed only from real completed rounds: the same rule is replayed over Coinbase 1-minute candles (about the last 24 h on first visit, then each new round is added when it ends). Saved in your browser (`localStorage`, key `pulseboard4.minstrip.v1`). The "outcome" is price direction over the round (close of minute 15 vs open of minute 1), not Kalshi's official settlement.
* One compact "at a glance" card: current price, this round's sparkline, round countdown, overall record.

Files: `index.html` (page), `minstrip.js` (strip, call rule, history), `indicators.js` (copied unchanged from Pulse Board 2's read-only source; only `compute` / `groupLean` are used; its own feed code is not started). Data: Coinbase public candles API (no key). No Kalshi feed, no proxy, no AI service.
No edge is guaranteed. Not financial advice. Independent hobby project, not affiliated with any exchange or AI lab.
