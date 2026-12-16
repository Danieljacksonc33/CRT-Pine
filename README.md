# CRT Pine

**Quarter Theory · Alert · Time · Bias**

TradingView Pine scripts for the CRT / Turtle system. Companion to:

| Repo | Role |
|------|------|
| [CRTBias_TradeManager](https://github.com/Danieljacksonc33/CRTBias_TradeManager) | MT5 test / build EA |
| [Turtle-EA](https://github.com/Danieljacksonc33/Turtle-EA) | MT5 production EA (Turtle) |

Pipeline: local Sandbox (try) → CRT EA (test) → Turtle (ship). This repo holds **chart-side Pine**, not the EA.

---

## Scripts in this repo

| File | What it does |
|------|----------------|
| [`CRT_ModelOne_London_123_WFlip.pine`](CRT_ModelOne_London_123_WFlip.pine) | **v6** · London **0:45 Chicago** gold M15 + H4 **1 / 2 / 3** + **M1** blue-line alert; daily, weekly, or monthly Bias / Ret; True Open lines; session overlays. Legend shorttitle: `CRT`. |
| [`CRT_Trading_Sessions.pine`](CRT_Trading_Sessions.pine) | **v6** · Standalone **Trading sessions** (London / Break / NY CST shades, O/C, range, avg). |

**How to use:** TradingView → Pine Editor → paste file → Add to chart. Use a **1-minute time-based chart** for the intended confirmation-close timing. Delete any old alert and create a new **Any alert() function call** alert; existing alerts retain the previous script snapshot. The alert is designed for the first available update after the M15 confirmation closes, but feed and notification delays can occur. TradingView compilation and live timing have not been independently verified.

---

## Done (in this Pine)

### Bias
- [x] Daily, weekly (default), or monthly Bias / Ret replay, including live midpoint and restoration rules
- [x] Panel: Bias / Ret for the selected timeframe; optional C1 and midpoint drawings
- [x] Side for Model One from current Bias, otherwise Ret; Waiting is neutral (or use manual side)

### Drawn liquidity / Model One
- [x] Gold candle **0:45 CST/CDT**
- [x] H4 ladder **1 / 2 / 3** (`f1` / `fNext`)
- [x] Fail/rotate, H4 break-while-waiting, engulf + H4 override
- [x] An H4 sweep of level 1 before confirmation promotes that candle's extreme to level 1 after the H4 closes
- [x] Confirm → level **1** red + blue **M1**
- [x] Watch windows for rotate/confirm (NY clock hours)

### Time / Sessions
- [x] Chicago gold time + NY watch filter for Model One
- [x] Session shades: London `0100-0300`, Break `0400-0700`, NY `0800-1100` **CST**
- [x] Session names, open/close lines, tick range, average (master toggle)
- [x] CRT inputs hidden from legend (`display.none`); **Show Sessions** + **Alert on Blue Line (M1)** in legend
- [x] Optional daily, weekly and monthly True Open overlays, each with a switch and a master switch. Default fixed UTC-5: daily 00:00, weekly Monday 18:00, monthly second Monday 00:00.

### Alert / Quarter Theory / trade logic
- [x] Pine **alert on Blue Line / M1** confirm (`CRT TICKER - BUYING|SELLING - Blue Line / M1 Confirmed`), only for buys below or sells above the weekly True Open. Equality or missing weekly data blocks the alert, not the blue line.
- [ ] Pine alerts for Bias / Ret change and level tap
- [x] **Quarter Theory** daily, weekly and monthly True Open overlays (weekly open also filters blue-line alerts)
- [ ] True Open entry filters
- [ ] Full CRT **Entry 1** (sweep → close inside → key zone) as Pine
- [ ] **Entry 2** (tap 1/2/3 + quarterly + TP = weekly DOL) — marks only so far
- [ ] SMT, spread, risk, news — EA-side (CRT / Turtle)

---

## Remains (product checklist)

1. **Entry 2** — take on tap 1/2/3 in session, correct side of quarterly open; TP = weekly DOL  
2. **True open / Quarter Theory** — use True Open overlays as entry filters  
3. **Session hard take gate** on EA (Pine shades exist; EA takes not gated yet)  
4. **More alerts** — Bias / Ret / level tap / news-style (M1 blue-line alert shipped)  
5. **SMT**, spread, risk — EA  
6. Port proven CRT modules → **Turtle**  

Update this README when a Pine piece ships.

The indicator displays a signal and does not place orders or implement EA risk, stop, target, or news controls. TradingView uses its chart feed and 15-minute True Open data, which can differ from MT5 broker candles and bid/ask quotes. The indicator's Bias/live behavior is intended to follow CRT Bias Trade Manager 3.08 but exact cross-platform parity is not guaranteed.

---

## License

MIT — same family as CRTBias_TradeManager / Turtle-EA unless noted otherwise.
