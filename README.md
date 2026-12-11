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
| [`CRT_ModelOne_London_123_WFlip.pine`](CRT_ModelOne_London_123_WFlip.pine) | **v6** · London **0:45 CST** gold M15 + H4 **1 / 2 / 3** + **M1** confirm + **Blue Line alert**. Side from **Weekly Bias / Ret**. **Sessions** (London / Break / NY CST). Legend shorttitle: `CRT`. |
| [`CRT_QuarterTheory_TrueOpens.pine`](CRT_QuarterTheory_TrueOpens.pine) | **v6** · Quarter Theory **True Opens** (CRT / Dango schedule). Real candle `open` on first bar at/after open time — stubs stay fixed when you scroll (not HA). TYO / TMO / TWO / TDO / LTO / AMTO / PMTO. |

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
- [x] CRT inputs hidden from legend (`display.none`); **Show Sessions** + **Alert on Blue Line (M1)** in legend

### Alert / Quarter Theory / trade logic
- [x] Pine **alert on Blue Line / M1** confirm (`CRT TICKER - BUYING|SELLING - Blue Line / M1 Confirmed`)
- [x] Pine **Quarter Theory True Opens** draw (`CRT_QuarterTheory_TrueOpens.pine`) — same schedule as CRT EA
- [ ] Pine alerts for Bias / Ret change and level tap
- [ ] True-open **entry filter** wired into Model One / Entry 2 (draw only for now)
- [ ] Full CRT **Entry 1** (sweep → close inside → key zone) as Pine
- [ ] **Entry 2** (tap 1/2/3 + quarterly + TP = weekly DOL) — marks only so far
- [ ] SMT, spread, risk, news — EA-side (CRT / Turtle)

---

## Remains (product checklist)

1. **Entry 2** — take on tap 1/2/3 in session, correct side of quarterly open; TP = weekly DOL  
2. **True-open hard entry filter** (Pine draw shipped; EA gate still open)  
3. **Session hard take gate** on EA (Pine shades exist; EA takes not gated yet)  
4. **More alerts** — Bias / Ret / level tap / news-style (M1 blue-line alert shipped)  
5. **SMT**, spread, risk — EA  
6. Port proven CRT modules → **Turtle**  

Update this README when a Pine piece ships.

---

## License

MIT — same family as CRTBias_TradeManager / Turtle-EA unless noted otherwise.
