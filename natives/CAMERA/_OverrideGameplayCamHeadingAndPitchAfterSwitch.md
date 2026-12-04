---
ns: CAMERA
aliases: ["_OVERRIDE_GAMEPLAY_CAM_HEADING_AFTER_SWITCH"]
confidence: rage.tools iter2-medium
---
## _OVERRIDE_GAMEPLAY_CAM_HEADING_AND_PITCH_AFTER_SWITCH

```c
// 0x712B37120B6C799B
void _OVERRIDE_GAMEPLAY_CAM_HEADING_AND_PITCH_AFTER_SWITCH(float p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044609C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Wraps heading to -pi..pi and stores it plus the 2nd float at 0x1476d4cc4/cc8 in the player-switch block; gamemodes calls it right after _START_PLAYER_MULTI_SWITCH. Sibling of 0xAE5F (same pair of floats); < OVERRIDE_LODSCALE_THIS_FRAME"
}
```
