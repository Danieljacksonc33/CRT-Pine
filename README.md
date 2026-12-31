# CRT Pine — Model One

**Turtle Bias · London 1/2/3 · Sessions · M1 Blue-Line Alert**

A TradingView Pine Script **v6** indicator for the CRT / Turtle system. It reads the higher-timeframe bias, marks the London gold candle and the H4 liquidity ladder (levels 1, 2, 3), confirms the entry on the M15/M1 touch, and draws take-profit levels on the opposite side.

Current version: **v2.4** (see [CHANGELOG](CHANGELOG.md)).

> The indicator displays signals and drawings only. It does not place orders and has no risk, stop or news controls.

## Related repositories

| Repo | Role |
|------|------|
| [CRTBias_TradeManager](https://github.com/Danieljacksonc33/CRTBias_TradeManager) | MT5 test / build EA |
| [Turtle-EA](https://github.com/Danieljacksonc33/Turtle-EA) | MT5 production EA (Turtle) |

## What it does

1. **Turtle Bias.** Replays closed Weekly (default), Monthly or Daily candles with the same rules as CRT Trade Manager 3.08. It shows a panel with **Bias** and **Ret Bias**. The trade side comes from the current Bias; if that is Waiting, from Ret; Waiting means neutral. A manual side can be used instead.
2. **Gold box.** Draws the **0:45 Chicago (CST/CDT)** M15 candle as the London reference.
3. **Levels 1 / 2 / 3.** Picks three H4 levels from candles that closed before the gold box, in the direction of the side. A level is valid until a later candle or wick taps it. After the gold box, a 4H candle (the one containing the gold box, or any after it) that closes on the near side of level 1 and has not been tapped becomes the new level 1; old 1 and 2 shift to 2 and 3. A 4H candle that wicks past level 1 also becomes level 1 through the sweep rule.
4. **Touch and confirmation.** A candle that taps level 1 during a watch window is the touch candle. If that candle (or a later one in a watch window) also taps level 2 or 3, the deepest tapped level becomes level 1 and the ladder shifts up behind it; the last tapping candle is the touch candle. The first later candle that closes beyond the touch candle confirms, **at any time of day**. Confirmation draws the **blue M1 line** from the touch candle and turns level 1 red.
   Watch windows (Chicago time): London 1:00–3:15, London Break 4:00–7:15, New York 8:00–11:15. A candle counts if it starts in a window, including the closing 15-minute candle (for example 3:00–3:15).
5. **Rotation.** If level 2 is tapped and fails, the ladder rotates (2 becomes 1, 3 becomes 2) and a new level 3 is chosen. An H4 close beyond level 1 also rotates the ladder; it never confirms by itself.
6. **Take profits.** TP1 / TP2 / TP3 sit on the opposite side of levels 1 / 2 / 3. They run for 24 hours from the gold box. When TP1 is mitigated, TP2 becomes TP1, TP3 becomes TP2, and a new TP3 is picked.
7. **Weekly-open filter.** Buys are allowed only below the selected True Open, sells only above it.
8. **Other drawings.** C1 box and 50% line, session shades with names, open/close lines, tick range and average, and True Open lines (daily, weekly, monthly).
9. **Alert.** One `alert()` call fires on the M1 blue-line confirmation:
   `CRT <TICKER> - BUYING|SELLING - Blue Line / M1 Confirmed`

## Install

1. Open TradingView and the Pine Editor.
2. Paste the contents of [`CRT_ModelOne_TurtleBias_Sessions.pine`](CRT_ModelOne_TurtleBias_Sessions.pine).
3. Click **Add to chart**. Check that the chart name reads `CRT v2.4`.
4. Use a time-based chart at or below the bias timeframe. A **1-minute chart** gives the intended confirmation timing.
5. Create the alert with the condition **Any alert() function call**. Delete old alerts first, because an existing alert keeps the script snapshot it was created with.

## Inputs

| Group | Setting | Default |
|-------|---------|---------|
| Bias | Use Turtle Bias / Ret for side | On |
| Bias | Turtle Bias timeframe | Weekly |
| Bias | Manual side (if bias is off) | Bearish |
| Model One | Gold box, fail/rotate, H4 lookback | On, On, 64 |
| Model One | Show TP1 / TP2 / TP3 | On |
| Model One | Alert on Blue Line (M1) | On |
| Sessions | London `0100-0300`, Break `0400-0700`, NY `0800-1100` (Chicago time) | On |
| True Opens | Daily / Weekly / Monthly, UTC-5 fixed | On |

## Limitations

- TradingView uses its own chart feed and 15-minute True Open data. These can differ from MT5 broker candles and quotes. Bias behavior follows CRT Trade Manager 3.08 but exact cross-platform parity is not guaranteed.
- The alert fires on the first update after the M15 confirmation closes. Feed and notification delays can occur.
- The ladder and alert are recalculated on the last bar, using up to 96 M15 candles from the gold candle.
- Compilation in TradingView and live alert timing have not been independently verified for this release.

## Roadmap

- [ ] Alerts for Bias / Ret change and level taps
- [ ] True Open as an entry filter
- [ ] Full CRT Entry 1 (sweep, close inside, key zone)
- [ ] Entry 2 (tap 1/2/3 with quarterly open, TP = weekly DOL)
- [ ] SMT, spread, risk and news handling (EA side)

## License

[MIT](LICENSE)
