---
ns: HUD
aliases: ["_SET_MISSION_HUD_FLASHING"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_STRIKE_THROUGH

```c
// 0xFFA7F63EF8C094CD
void _SET_MISSION_HUD_ITEM_STRIKE_THROUGH(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD7D0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model byte +0x191 with notify; set from a generic field setter (case 9) and cleared with _SET_MISSION_HUD_ITEM_VISIBLE(0) in HUD teardown. Meaning guessed; sorts before _ITEM_SUBTITLE_STRING."
}
```
