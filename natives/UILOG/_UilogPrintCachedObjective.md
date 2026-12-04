---
ns: UILOG
confidence: verified-medium
---
## _UILOG_PRINT_CACHED_OBJECTIVE

```c
// 0x2138E9FF1666FAAD
void _UILOG_PRINT_CACHED_OBJECTIVE(int durationMs);
```

Displays the cached objective text (set with UILOG_SET_CACHED_OBJECTIVE) on the HUD for the given duration in milliseconds, or until cleared when the duration is -1.

### Behaviour
- Does nothing when the cached text is empty (nothing set, set with an empty text object, or after _CLEAR_CACHED_OBJECTIVE): `UILOG_HAS_DISPLAYED_CACHED_OBJECTIVE` stays false.
- With a positive duration the text is displayed, then disappears after that many milliseconds: print(2000) was displayed at 0.5 s and not displayed at 3 s; print(5000) was gone after 6 s.
- With -1 the text did not time out: still displayed 4.5 s after the call, even after an earlier timed print had expired.
- After a timed display expired, the text stays cached: a new print re-displays it without a new set.
- Scripts pass 7500 (433 of 500 sampled calls), -1 (52) and 5000 (3).

### Static notes
The handler stores the duration at +0x530 of the cached objective object and sets the displayed flag at +0x535 (only when the cached text is non-empty). It does not use a game script thread.

### Uncertain
The exact duration was measured only coarsely (about half a second to a few seconds of margin). Whether -1 ever expires (for example on a screen change) was not checked.

## Parameters
* **durationMs**: How long to display the objective, in milliseconds. -1 keeps it displayed until it is cleared.

## Examples
Show an objective text for two seconds

```lua
UilogSetCachedObjective(CreateLocalizedText(0, 0xAD12E456, nil))
UilogPrintCachedObjective(2000)
```

## Research
```json
{
 "rva": "0x044CCCA0",
 "calls": 602,
 "arg_cells": 1,
 "return_cells": 0
}
```
