# Changelog

## 1.0.6 - 2026-12-08

- Allow a running timeout to be stopped early by selecting it again, preserving
  the score recorded when it was called.
- Move the timeout controls closer to the set timer and use a consistent
  responsive font size for all clocks and timers.
- Add borders to rally scores and place rotation markers in separate cells.

## 1.0.4 - 2026-12-08

- Centered the enlarged set timer and two-minute countdown, with the countdown
  faint until started.
- Aligned the local clock, team timeouts, set timer, and app icons in the top row.
- Split the rally strip into red and blue rows and marked the first point of
  each serving rotation.

## 1.0.3 - 2026-11-24

- Added a save icon to download set scores, timing, first server, and the event
  timeline as YYYYMMDD_HHMM_HHMM.log using local start/end times. In-progress
  exports use the save time as their end time.
- Tightened vertical spacing and control sizes to leave more room for scores.
- Moved the rally strip to the bottom of the display with a transparent background,
  below the two-minute countdown.
- Removed borders and standardized timer text sizing. The set timer's colon
  remains centered on the display as its duration changes.
- Moved the enlarged set and system clocks to the top, removed the visible SET
  label, and formatted system time as 24-hour HH:MM:SS.
- Centered volleyball selectors above the scores and scaled selected/unselected
  balls to 1.5/0.5 times their original size.
- Removed the visible rally heading while retaining the rally strip.
- Fixed rally strip squares to show the scoring team's running score.

## 1.0.2 - 2026-11-24

- Added a red and blue rally strip and volleyball buttons for selecting the first server.
- Added a running-score step chart to the completed-set recap, including corrections.

## 1.0.1 - 2026-11-24

- Added the # statistics button and an offline set timeline showing event time,
  team, rotation, and score for points, corrections, timeouts, and set transitions.
- Added first-server selection. Both teams start in rotation 1 and rotate on
  gaining serve. Score corrections recalculate rotations from remaining points.
- Timeout entries preserve the score when called, with the calling team first.
- Statistics are cleared on a confirmed new set or page reload.

## 1.0.0

- Introduced offline red and blue seven-segment scoring, win-by-two rules,
  score corrections, winner indicators, and completed-set summaries.
- Added manual and hourly two-minute countdowns, set duration, and two
  30-second team timeouts with saved score snapshots.
- Added full screen, help, reset confirmation, transparent overlays, and
  enlarged icons and timer text.
