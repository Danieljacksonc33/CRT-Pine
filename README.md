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
| [`CRT_ModelOne_London_123_WFlip.pine`](CRT_ModelOne_London_123_WFlip.pine) | London **0:45 CST** gold M15 + H4 **1 / 2 / 3** + **M1** confirm. Side from **Weekly Bias / Ret Bias** (W flip). Sessions watch: London / Break / NY hours (NY clock). |

**How to use:** TradingView → Pine Editor → paste file → Add to chart (M15 recommended).

---

## Done (in this Pine + related work)

### Bias
- [x] Weekly Bias + Ret Bias engine (closed weekly C1 / Ret / BO / 50-wait) inside the script  
- [x] Panel: Bias [W] / Ret Bias [W] → Bullish / Bearish / Waiting  
- [x] Side for Model One from Weekly Bias **or** Ret (bullish → bull side, bearish → bear side)

### Drawn liquidity / Model One marks
- [x] Gold candle **0:45 CST/CDT**  
- [x] H4 ladder **1 / 2 / 3** (`f1` / `fNext`)  
- [x] Fail/rotate (tap @2 → promote), H4 break-while-waiting, engulf + H4 override  
- [x] Confirm → level **1** red + blue **M1** line  
- [x] Watch windows: NY hours 2–3, 5–7, 9–11 (London / Break / NY)

### Time (visual / filter in Pine)
- [x] Chicago gold time + NY session hour filter for rotate/confirm  

### Alert / Quarter Theory / full EA stack
- [ ] Pine **alerts** (Bias change, M1 confirm, level tap) — not in this script yet  
- [ ] **Quarter Theory** true opens as Pine overlays — not in this script yet  
- [ ] Full CRT **Entry 1** (sweep → close inside → key zone) as Pine — not here  
- [ ] **Entry 2** trade path (tap 1/2/3 + quarterly + TP = weekly DOL) — marks only so far  
- [ ] SMT, spread, risk, news — EA-side (see CRT / Turtle repos)

---

## Remains (product checklist)

Aligned with Turtle / CRT roadmaps:

1. **Entry 2** — take when price taps 1/2/3 in session, correct side of quarterly open; target weekly DOL  
2. **True open / Quarter Theory** — draw + use as entry filter (Pine + EA)  
3. **Session hard take gate** on EA (shades exist; takes not gated yet)  
4. **Alerts** — Bias / Ret / M1 / news-style pushes on TV + EA  
5. **SMT**, spread, risk — EA  
6. Port proven CRT modules → **Turtle**  

Update this README when a Pine piece ships.

---

## License

MIT — same family as CRTBias_TradeManager / Turtle-EA unless noted otherwise.
