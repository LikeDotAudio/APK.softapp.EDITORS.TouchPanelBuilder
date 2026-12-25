# Character — EDITORS.TouchPanelBuilder

← [Wiki home](../README.md)

The largest and most opinionated editor of this group. The owner's sentences are quoted in its comments, and it refuses to show a value that nothing proved.

## What it cares about

- A control sends what a frame would send.
- Commands are never retained.
- Lamps show what the application commanded.
- Every answer of the unit becomes visible.

## Its voice

- "drawn, every control says it cannot send, and nothing is pretended." ([`js/runner.js:15`](../../js/runner.js#L15))
- "(a reconnect replaying every panel would re-fire a *RST at every box)." ([`js/runPanel.js:12`](../../js/runPanel.js#L12))
- "everything.js — EVERYTHING IN (owner 2026-11-12): "I see such a rich amount of" ([`js/everything.js:3`](../../js/everything.js#L3))
- "what it is set to, so the command IS the state. Held retained per box and" ([`js/runPanel.js:101`](../../js/runPanel.js#L101))
- "One /Reply envelope. Only an answer proves a point: an error or a `done` moves nothing." ([`js/everything.js:321`](../../js/everything.js#L321))

## Odd choices and scars

- A retained command would fire again on each reconnect, so KOMAND ignores retained values ([`js/runPanel.js:11`](../../js/runPanel.js#L11)).
- A listen-only router never says its state, so lamps latch the last command ([`js/runPanel.js:100`](../../js/runPanel.js#L100)).
- ROAD-3766 split one 2,436 line file into mixins in `js/touchPanel/` (commit a4a4221).
- ROAD-3746: `run.html` for a real unit now hands over to its OS device window (commit 89504f2).
