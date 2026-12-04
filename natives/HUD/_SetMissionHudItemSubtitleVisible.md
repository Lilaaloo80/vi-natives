---
ns: HUD
aliases: ["_SET_MISSION_HUD_ITEM_HAS_VALUE"]
confidence: rage.tools iter2-medium
---
## _SET_MISSION_HUD_ITEM_SUBTITLE_VISIBLE

```c
// 0x4A35BECC7F043BEC
void _SET_MISSION_HUD_ITEM_SUBTITLE_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD8C0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Gated mission HUD model byte +0x198 with notify; every site passes (value given to _SET_MISSION_HUD_ITEM_SUBTITLE_STRING != 0) right after it, cleared with _ITEM_VISIBLE(0). Order SUBTITLE_STRING < x < TEXT_STRING."
}
```
