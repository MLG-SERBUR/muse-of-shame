# KikuVRCTan dropdown left-margin bug: every fix attempt

Source gist: https://gist.github.com/MLG-SERBUR/ab69bcef9cb6db8f214e345e40f2b29d

# The dropdown margin bug: every attempt to fix it

The bug: opening the Mic dropdown shoved everything in the settings pane to the right, leaving a blank strip on the left. Closing the dropdown moved it back. Only the Mic dropdown did this, because its selected device name is longer than the pane is wide.

- **2026-12-14 12:45 PT** — Guess: opening the dropdown was shrinking the saved pane width. Change: stop letting temporary layout changes overwrite the saved width. Result: still shifted.
- **2026-12-22 12:36 PT** — Guess: the dropdown list was getting cut off at the bottom of the window. Change: scroll the pane up when a dropdown opens. Result: wrong problem entirely, nothing was being cut off. The change also used something that doesn't exist, failed to build, and was thrown away.
- **2026-12-22 12:51 PT** — Guess: opening the dropdown made the pane scroll sideways. Change: block that sideways scroll and lock the pane's position. Result: built fine, still shifted on the real PC.
- **2026-12-23 03:29 PT** — Guess: the sideways scroll was coming from a different part of the dropdown than blocked before. Change: block it from the whole dropdown. Result: still shifted.
- **2026-12-23 14:15 PT** — The user's own observation: when a dropdown opens, everything resizes to fit the next-widest dropdown, and nothing should be centered anyway — it should fill the pane. Change: force the pane contents to fill the pane width. Result: user reported the exact same shift.
- **2026-12-23 22:58 PT** — Found it, by actually running the app here and looking at it: the sections inside the pane (Voice, VRChat, API keys, etc.) were still sizing themselves to their widest item and centering, one level deeper than the previous change reached. Change: make those sections fill the width too. Result: verified here — dropdowns now fill the pane with no indent. Waiting on confirmation on Windows.
