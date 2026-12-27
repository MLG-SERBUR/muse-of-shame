# KikuVRCTan feed scroll bug: every fix attempt

Source gist: https://gist.github.com/MLG-SERBUR/ef85129e756619f4dca8d3281733b2f6

# The feed scroll bug: every attempt to fix it

The bug: the feed showed newest entries at the top because keeping new entries pinned at the bottom of a chronological list kept breaking. Reverse order is hard to skim.

- **Before 2026-12-27** — Attempts to scroll to the bottom when entries arrived. Result: the list is virtualized, so its total height is an estimate. One scroll-to-bottom landed short of the real bottom, and the code read that as "user scrolled up" and stopped following. Gave up, shipped newest-first.
- **2026-12-27 13:25 PT** — User asked to retry. Change: chronological order, re-pin to bottom on every layout update until the offset actually reaches the growing scrollable height, ignore scroll events for 750ms after a pin so landing short doesn't unstick. Result: synthetic test passed. Real mouse wheel couldn't scroll up at all — entries arriving every 2s kept re-pinning, so the ignore window never lapsed.
- **2026-12-27 13:46 PT** — Change: wheel-up unsticks immediately. Result: synthetic scroll passed, real wheel still couldn't go back up after returning to the bottom. The scroll viewer marks wheel events handled before the handler sees them; synthetic scroll bypassed that. False pass.
- **2026-12-27 14:09 PT** — Change: receive handled wheel events too. Result: scrolling worked, but following randomly stopped.
- **2026-12-27 14:14 PT** — User said look online. Found it: WinUI has built-in chat anchoring. `VerticalAnchorRatio="1"` on the ScrollViewer — at the bottom, the view tracks the growing end; scrolled up, position holds. Deleted all manual pin/stick/wheel logic (45 lines). Result: user confirmed it works well with the real wheel. Random unpin not seen yet.

Lesson: the platform already solved chat scrolling. Manual pinning fought user input in ways synthetic tests didn't reproduce.
