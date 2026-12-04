---
ns: HUD
confidence: rage.tools estimate low
---
## _SET_MISSION_HUD_OBJECTIVE_VISIBLE

```c
// 0xCFD6BFD1A35A78BB
void _SET_MISSION_HUD_OBJECTIVE_VISIBLE(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CDBF0",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: gated mission HUD model byte +0x1a4 with notify; set 1 when the model is registered and a player context activated, cleared by an 11 s script timer and teardown (mirror f_D8). Element guessed; order NOTIFICATION_VISIBLE < x < OFFSET_FOR_BLIP."
}
```
