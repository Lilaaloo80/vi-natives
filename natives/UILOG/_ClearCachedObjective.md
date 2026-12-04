---
ns: UILOG
aliases: ["_UILOG_CLEAR_CACHED_OBJECTIVE"]
confidence: verified-medium
---
## _CLEAR_CACHED_OBJECTIVE

```c
// 0xD884BE07200F2BE8
void _CLEAR_CACHED_OBJECTIVE();
```

Clears the cached objective text and removes it from the HUD if it is being displayed.

### Behaviour
- While an objective was displayed with duration -1, calling this made it disappear (screenshot) and `UILOG_HAS_DISPLAYED_CACHED_OBJECTIVE` went from true to false.
- The cached text is emptied, so a following `_UILOG_PRINT_CACHED_OBJECTIVE` does nothing until a new text is set (HasDisplayed stayed false after a print without a new set).
- Safe to call when nothing is cached.
- Scripts call it when a step ends or the objective changes (2893 call sites).

### Static notes
The handler takes the native lock and clears the text of the cached objective object (first text byte at +0x130 set to 0). It takes no arguments and does not use a game script thread.

### Uncertain
Whether anything else in the objective object (step counters and states set by the related _UILOG_SET_CACHED_OBJECTIVE_STEP_* natives) is reset was not tested.

## Examples
Show an objective, then remove it

```lua
UilogSetCachedObjective(CreateLocalizedText(0, 0xAD12E456, nil))
UilogPrintCachedObjective(-1)
Wait(1500)
ClearCachedObjective()
```

## Research
```json
{
 "rva": "0x044BC7A0",
 "calls": 2893,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "clears the cached objective byte +0x130 of the UILOG object (shared with UILOG_SET_CACHED_OBJECTIVE/CLEAR_GPS_PLAYER_WAYPOINT) and notifies the binding; 2893 calls; the script dump's UILOG_CLEAR_CACHED_OBJECTIVE breaks the order, so the command name lacks the prefix",
 "estimate": "UILOG::_UILOG_CLEAR_CACHED_OBJECTIVE",
 "estimate_confidence": "medium",
 "estimate_evidence": "order-audit: local: odd one out among BLIP_ADD_MODIFIER < BLIP_ADD_STYLE < BLIP_REMOVE_MODIFIER < BLIP_SET_STYLE < UILOG_CLEAR_CACHED_OBJECTIVE < CLEAR_GPS_PLAYER_WAYPOINT < CLOSE_ALL_UIAPPS < MAP_ENABLE_REGION_BLIP < ADD_COVER_POINT; "
}
```
