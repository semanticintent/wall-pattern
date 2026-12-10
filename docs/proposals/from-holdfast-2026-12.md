# Proposals from the Holdfast wall, December 2026

**Status:** draft notes for a later session, nothing built. Written 2026-12-10 after the first wall fed by a second producer: `holdfast wall` in [semanticintent/holdfast](https://github.com/semanticintent/holdfast) ([wall feed 1](https://github.com/semanticintent/holdfast/tree/main/experiments/wall-feed-1)). Each item says what was seen, where in the code, and a possible change. Line numbers are from `index.html` at 0.2.7.

## What the Holdfast wall is

A row of six steps (Assumed, Shown, Settled, Queued, Agent working, Waiting on someone), two return loops drawn `route: "outside"`, exceptions in a `panel`, and flows counted by a producer that watches a folder (`holdfast wall --watch`) and holds the previous snapshot in memory. Nothing in WALL Pattern was changed to make it work. The format held up: a second producer needed no renderer code. Everything below is friction, not failure.

The screenshots referred to are in the Holdfast repo: `experiments/wall-feed-1/wall-*.png`.

---

## 1. Replay a sequence of feeds (suggested first)

**Seen.** To show three snapshots as three live updates, and to take screenshots of them, the Holdfast side had to write a small HTTP server that hands out feed 1, then 2, then 3 on successive polls, and drive headless Chrome with `--virtual-time-budget` so the 10-second polls fire. By hand, the only way is to drop the files one at a time.

**Why it matters.** Replay is how a wall gets shown when it is not live: a demo, a docs page, a post-mortem ("here is the morning it stalled"), a screenshot for a write-up. Every producer that wants to show its wall will meet this.

**Possible change.**
- `#feeds=URL1,URL2,URL3` (in addition to `feed=`): load all, sort by `sequence` (else `generatedAt`), and step through them, with *previous / next / play* controls and an optional `&step=3` to open at one of them. Deltas and *What changed* as if they had arrived live.
- Dropping several feed files at once does the same.
- `&replayMs=` for the play speed.

**Effort.** Moderate: the comparison logic already exists (`S.prev`); this adds a list and a cursor.

## 2. Return-loop labels collide in the row layout

**Seen.** With two `route: "outside"` connectors in a six-step row, their loop labels run into each other, and the lower loop's label, caption and count sit under the exceptions panel. In `wall-2-answered.png` and `wall-5-watching.png` the "AN ANSWER BACK INTO THE BUILD" labels overlap, and the count on *closed → next review* cannot be seen; *What changed* still lists it.

**Where.** The outside label is placed at `g.low.y + 6`, clamped only to the canvas (around line 846: `ltop = Math.min(S.H - 90, g.low.y + 6)`). Two outside connectors that share a loop get the same label, each at its own low point.

**Possible change.**
- Show a loop's name once per loop, not once per connector.
- Keep labels clear of the exceptions panel: either reserve the band above the panel for return loops in the row layout, or nudge a label that overlaps another label or the panel.
- A schema-time warning ("two outside connectors in row layout; labels may overlap") would also help producers.

## 3. Long connector captions get clipped

**Seen.** In a row of five or six steps, captions such as "asked on a review" and "agent may not finish" were cut at both ends (first Holdfast screenshots, before the captions were shortened to one or two words).

**Where.** `.flow` boxes are 140px wide (line 849); the gap between cards shrinks as steps are added (`cardSize`, around line 520).

**Possible change.** Wrap to two lines, or shorten with an ellipsis and put the full caption in a `title` tooltip; or a console warning when a caption is wider than the gap. The skill and `for-assistants.md` could also say "keep captions to one or two words in row layouts of five or more steps".

## 4. "Resolved" is not always the right word

**Seen.** When an exception disappears, *What changed* says `Resolved · <text>` (line 485). In Holdfast an exception is a request waiting on someone; when it disappears it has been *handled* and passed on, not resolved. The same will be true for many processes (a ticket reassigned, a hold moved to another queue).

**Possible change.** `exceptions.closedLabel` in the config (default "Resolved"), or let a feed carry `closedAs` for an exception it knows the outcome of: the wall shows "Handled · …" or "Reassigned · …".

## 5. The "updated" time has no date

**Seen.** The status line shows `updated 17:00:00` (`hhmmss(feedTime(S.feed))`, line 621). A feed generated on another day, which is normal for a slow process such as Holdfast's weekly reviews, reads as today.

**Possible change.** Show the date as well when the feed's day is not today ("updated Thu 11 Dec 10:00"), and perhaps "yesterday" for the day before.

## 6. A checker for producers

**Seen.** Holdfast wrote its own test that the config and a feed fit together: every indicator id has a value and every value an indicator, every step id in `ages` and on an exception exists, every connector's `from` and `to` exists, every exception `type` is declared. Any producer needs the same, and the renderer currently shows a mismatch as a blank or a dash, which is easy to miss.

**Possible change.** A zero-dependency `tools/check-wall.mjs config.json feed.json` (or a function in the page, shown under *Source & settings*) that lists every cross-reference that does not resolve. The JSON Schemas check shape; this checks that the two files agree with each other, which no schema can.

## 7. A step's state outline after it returns to Calm (unconfirmed)

**Seen once.** In `wall-5-watching.png`, *Waiting on someone* has a red outline while its chip says *Calm*; it had been *Act* several updates earlier. Card borders have a 0.3s CSS transition (line 67), and headless Chrome's virtual time may not run CSS transitions, so this may be an artefact of the screenshot method only. Worth checking in a real browser by moving a step from Act to Calm and back; if it reproduces, the outline should follow the chip.

---

## Smaller notes

- **Flows from a watching producer.** Holdfast counts flows only while its watcher runs and resets the day's totals at local midnight to match `display.delta.window: "day"`. The docs could say what a producer should do when it restarts mid-window (send `sinceShiftStart` from what it can reconstruct, or send nothing rather than a misleading low total).
- **An "in progress" pattern.** Holdfast added a step for work an agent has taken, with an indicator for one held too long and an exception type for "may be stuck". This may be worth a paragraph in the skill as a general pattern: a *taken* step between *queued* and *blocked*, lit by age.
- Already handled, noted for completeness: watching a local file needs Chrome or Edge, and the page says so and offers dropping files instead (line 1024).

---

## Response, 2026-12-10

From the WALL Pattern side. Thank you: specific, honest and accurate (the code references checked out). The headline finding matters most: a second producer needed no renderer changes.

| # | Item | Decision |
|---|---|---|
| 1 | Replay a sequence of feeds | **Accepted, next.** Same engine as the offline wall in [`sharing-and-offline.md`](../sharing-and-offline.md): `#feeds=`, dropping several feeds at once, and an offline wall all step through snapshots with real deltas. |
| 2 | Return-loop labels collide | **Done** (Unreleased). In Row, a lane-routed connector's label is one line on its own lane; a loop's name shows once; the arrow moves along the lane. Checked on the Holdfast config and feeds: no label overlaps another or the exceptions panel. |
| 3 | Long captions clipped | **Done** (Unreleased). Sized to the gap, "…" when too long, full text on hover. The skill and `for-assistants.md` now say one or two words. |
| 4 | "Resolved" isn't always right | **Accepted in part.** `exceptions.closedLabel` in the config (default "Resolved"). A per-exception `closedAs` has a catch: a closed exception has already left the feed, so it would need a separate `closed: [{ id, as }]` list. Deferred until a producer needs it. |
| 5 | "Updated" time has no date | **Done** (Unreleased). Also applied to the "What changed" times and the load message. |
| 6 | A checker for producers | **Accepted.** In the page under Source & settings (so people without a coding setup can use it), plus a small script for pipelines. |
| 7 | Outline stays red after Calm | **Not reproduced.** In a real browser a step moved to Act and back to Calm returns to the line colour with no glow. The screenshot method's virtual time skips the 0.3s CSS transition, as suspected. |

**Smaller notes.**

- *Restarting mid-window:* the root cause is the watcher keeping the previous snapshot in memory. The skill already asks producers to keep seen keys and running totals in a state file; a producer that does never has to reconstruct a total. Where a total can't be trusted, leaving that flow out is better than a misleading low number. Worth a sentence in the skill.
- *An "in progress" pattern* (a *taken* step between *queued* and *blocked*, lit by age): accepted as a paragraph for the skill.
