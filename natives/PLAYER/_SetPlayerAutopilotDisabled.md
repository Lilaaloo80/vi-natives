---
ns: PLAYER
aliases: ["_SET_PLAYER_BEHAVIOUR_OVERRIDE_BIT"]
confidence: rage.tools estimate low
---
## _SET_PLAYER_AUTOPILOT_DISABLED

```c
// 0xDE8BEF85898FC871
void _SET_PLAYER_AUTOPILOT_DISABLED(BOOL p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507BD0",
 "calls": 78,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: local player behaviour record byte +5 bit 0x10 = arg1 (0x02/0x04 are the CONTROL/CAMERA bits); arg2 aborts the player vehicle's autopilot task (0x224..0x226) in state 2. Scripts (1,1) in missions near cinematic cam, (0,1) at cleanup."
}
```
