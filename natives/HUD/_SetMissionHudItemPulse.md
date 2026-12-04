---
ns: HUD
aliases: ["_SET_MISSION_HUD_VISIBLE"]
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_ITEM_PULSE

```c
// 0x0A0B3C3BB7F62F27
void _SET_MISSION_HUD_ITEM_PULSE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CD6E0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model byte +0x190 with notify; bankheistfinale clears model f_8 and passes it when the loot meter completes, right before _SET_MISSION_HUD_ITEM_METER_PROGRESS(1.0). Meaning guessed; order METER_PROGRESS < x < ITEM_STATE."
}
```
