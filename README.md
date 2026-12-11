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
| [`CRT_ModelOne_London_123_WFlip.pine`](CRT_ModelOne_London_123_WFlip.pine) | **v6** · London **0:45 CST** gold M15 + H4 **1 / 2 / 3** + **M1** confirm. Side from **Weekly Bias / Ret**. **Sessions** (London / Break / NY CST) with O/C, range, avg. Legend shorttitle: `CRT`. |

**How to use:** TradingView → Pine Editor → paste file → Add to chart (M15 recommended).

---

## Done (in this Pine)

### Bias
- [x] Weekly Bias + Ret Bias engine (closed weekly C1 / Ret / BO / 50-wait)
- [x] Panel: Bias [W] / Ret Bias [W]
- [x] Side for Model One from Weekly Bias **or** Ret (or manual)

### Drawn liquidity / Model One
- [x] Gold candle **0:45 CST/CDT**
- [x] H4 ladder **1 / 2 / 3** (`f1` / `fNext`)
- [x] Fail/rotate, H4 break-while-waiting, engulf + H4 override
- [x] Confirm → level **1** red + blue **M1**
- [x] Watch windows for rotate/confirm (NY clock hours)

### Time / Sessions
- [x] Chicago gold time + NY watch filter for Model One
- [x] Session shades: London `0100-0300`, Break `0400-0700`, NY `0800-1100` **CST**
- [x] Session names, open/close lines, tick range, average (master toggle)
- [x] CRT inputs hidden from legend (`display.none`); only **Show Sessions** in legend

### Alert / Quarter Theory / trade logic
- [ ] Pine **alerts** (Bias change, M1 confirm, level tap)
- [ ] **Quarter Theory** true opens as overlays / entry filter
- [ ] Full CRT **Entry 1** (sweep → close inside → key zone) as Pine
- [ ] **Entry 2** (tap 1/2/3 + quarterly + TP = weekly DOL) — marks only so far
- [ ] SMT, spread, risk, news — EA-side (CRT / Turtle)

---

## Remains (product checklist)

1. **Entry 2** — take on tap 1/2/3 in session, correct side of quarterly open; TP = weekly DOL  
2. **True open / Quarter Theory** — draw + use as entry filter (Pine + EA)  
3. **Session hard take gate** on EA (Pine shades exist; EA takes not gated yet)  
4. **Alerts** — Bias / Ret / M1 / news-style on TV + EA  
5. **SMT**, spread, risk — EA  
6. Port proven CRT modules → **Turtle**  

Update this README when a Pine piece ships.

---

## License

MIT — same family as CRTBias_TradeManager / Turtle-EA unless noted otherwise.
