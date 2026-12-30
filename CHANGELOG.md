# Changelog

All notable changes to this project are listed here. The version is also shown in the script header and in the chart name (`CRT vX.Y`).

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
