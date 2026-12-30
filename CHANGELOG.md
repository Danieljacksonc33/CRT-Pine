# Changelog

All notable changes to this project are listed here. The version is also shown in the script header and in the chart name (`CRT vX.Y`).

## v1.5

- A 4H candle that contains the gold box, or comes after it, and closes on the near side of level 1 (below it on a bearish day, above it on a bullish day) becomes the new level 1 if its extreme has not been tapped. Old levels 1 and 2 shift to 2 and 3, and any waiting touch is cleared.

## v1.4

- Watch windows now include the closing 15-minute candle of each window (Chicago time): London 1:00–3:15, London Break 4:00–7:15, New York 8:00–11:15. A tap at 3:00–3:15 now counts.

## v1.3

- The confirming candle can close at any time; it is no longer limited to the watch windows.
- The touch candle, and taps that shift the ladder, still need a watch window.

## v1.2

- If the first touch candle taps level 1 together with level 2 or 3, the deepest tapped level becomes level 1 and that candle is the touch candle.

## v1.1

- Take profits TP1 / TP2 / TP3 on the opposite side of levels 1 / 2 / 3, with `Show TP` and color inputs.
- TPs run 24 hours from the gold box. When TP1 is mitigated, TP2 becomes TP1, TP3 becomes TP2, and a new TP3 is chosen.
- Version tag added to the script header and chart name.

## v1.0

- Turtle Bias (Weekly / Monthly / Daily) replay and panel; side from Bias, then Ret.
- Gold M15 box at 0:45 Chicago time and H4 levels 1 / 2 / 3 with an "already taken" filter.
- Touch, confirmation and blue M1 line; fail/rotate ladder; confirmed-failure rule.
- Weekly True Open gate for the alert, and an alert at the M15 confirmation close.
- Session shades (London, London Break, New York), True Open lines, C1 box and 50% line.
