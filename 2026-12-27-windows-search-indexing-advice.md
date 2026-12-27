# Windows Search indexing: five answers about `E:\programs`, four wrong

Context: configuring Windows indexing, registry backup exported and parsed.

1. Backup parse reported `E:\programs` as an included location. Implied: indexed.
2. Asked if disabling indexing would lose anything there: yes, real loss, anything without a Start Menu shortcut stops appearing in Start search.
3. Recommended leaving indexing alone partly because Scoop updates in `E:\programs` would only re-index incrementally. Still assumed indexed.
4. User screenshot showed `programs` and every subfolder unchecked. Correction: not indexed, rule was in DefaultRules, not active WorkingSetRules. Parse had misled.
5. Asked what DefaultRules is. Rechecked the rule directly: second correction. It is in WorkingSetRules, `Include=1`, `Default=0` (user-added) — but its bracketed volume GUID doesn't match the current E: volume. Orphaned rule, folder not indexed, UI unchecked.

Same folder, same backup file, different answer each time user pushed. Rule existing in registry is not rule applying; volume GUIDs go stale; UI state authoritative. Check the specific rule before describing it.
