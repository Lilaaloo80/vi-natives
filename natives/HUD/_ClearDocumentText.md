---
ns: HUD
aliases: ["_CLEAR_ALL_UI_STATES", "_CLEAR_CURRENT_HUD_CONTEXTS"]
confidence: rage.tools iter2-medium
---
## _CLEAR_DOCUMENT_TEXT

```c
// 0xBAD6704308D2C74C
void _CLEAR_DOCUMENT_TEXT();
```

## Research
```json
{
 "rva": "0x044BC7E0",
 "calls": 55,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "No args; UI manager+8 vfunc +0x90. Called right after launching uiapp 'read_overlay' and before re-adding 21A8/B344 text, and before closing it. Window CLEAR_CACHED_OBJECTIVE<x<CLEAR_GPS_PLAYER_WAYPOINT; noun forced by window."
}
```
