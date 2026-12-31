# Changelog

All notable changes to this project are listed here. The version is also shown in the script header and in the chart name (`CRT vX.Y`).

## v2.4

- Fixed the confirmation disappearing when the 4H candle containing it closed. A 4H rule now only considers 4H candles that had already closed at that bar, so a later candle no longer vetoes an earlier rule and the setup rebuilds the same way before and after the 4H close.

## v2.3

- The debug table gains a `log:` line that records what formed or cleared a confirmation (`CONF`, `TAP`, `H4 swept/break/closer`). No logic change.

## v2.2

- After a confirmation, the confirmed level is drawn as a separate red line labelled `R` and stays in place. A fresh level 1/2/3 ladder sits above it.
- Level 1 of the new ladder is the extreme of the confirming 4H candle when it is nearer than the next 4H level.

## v2.1

- Once confirmed, the confirmation is removed only when price taps level 1 or level 2, at any time of day. A tap of level 2 makes it the new level 1; a tap of level 1 keeps it and starts a new search for confirmation.

## v2.0

- A confirmation lost for any reason other than a tap is restored.
- The extreme of the confirming 4H candle is inserted as the nearest level above level 1.

## v1.9 – v1.6

- A 4H close beyond level 1, or a 4H sweep, no longer cancels or rotates an existing confirmation, including when the confirming 15-minute candle is the last one of its 4H candle.
- Removed the rule that cancelled the confirmation and rotated the ladder when the confirming candle's 4H close was beyond level 1.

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
