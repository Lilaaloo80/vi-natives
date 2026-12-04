---
ns: PED
aliases: ["_SET_MAX_GAME_POWER_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_MAX_POWER_FOR_SPORTS_PED

```c
// 0x13F607AA1635F0E1
void _SET_MAX_POWER_FOR_SPORTS_PED(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A904F0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: (ped,float): sports ped component (shared with _SET_SPORTS_PED_FLAG) +0xcb8 = value; set to 0.1 when the ped is the player. Window forces SetL..SetMaxH; quantity guessed"
}
```
