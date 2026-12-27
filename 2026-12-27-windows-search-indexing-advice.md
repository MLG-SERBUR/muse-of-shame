# Windows Search indexing: advice for a problem that didn't exist

The ask: index only program folders so apps can launch from Start search, no other indexing needed.

- **First answer** — Classic mode, index only the two Start Menu shortcut folders, uncheck everything else, rebuild. Overbuilt: app launching never needed the index. Start search reads Start Menu shortcut folders directly; even with the Windows Search service disabled, apps and settings still show up. Only file search degrades.
- **Live check** — Classic already on, indexing complete, 10,798 indexed, 0 pending. The actual problem (Enhanced mode, 2.1M indexed, ~1.8M pending, E: pegged) had been fixed ten days earlier by switching to Classic. Current state was already fine; steady-state cost near zero.
- **Backup parse** — Exported the Windows Search registry key, parsed it, reported `E:\programs` as an included location and warned trimming would lose searchability there. Wrong twice: first claimed it was in DefaultRules, then rechecked and found it in WorkingSetRules with `Include=1` — but its bracketed volume GUID didn't match the current E: volume, and the UI showed the folder unchecked. Orphaned rule, folder not indexed. The user's screenshot caught it, not the parse.
- **Reality check** — User: "but there's none pending and it's only 10k so I don't think so." Correct. Recommendation flipped to leave it alone.
- **Decisive test** — `Procmon64` from `E:\programs` shows in Start search anyway, via a shortcut in the per-user Start Menu Programs folder. Index never involved.

Lesson: check whether the mechanism is needed at all before configuring it, and whether the problem still exists before fixing it. A registry rule existing is not the rule applying — volume GUIDs go stale, UI state is authoritative.
