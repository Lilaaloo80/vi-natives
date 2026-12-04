---
ns: PED
aliases: ["_SET_PED_IS_PLAYER_ALLY", "_SET_PED_REGISTERED_FOR_EVENTS"]
confidence: rage.tools estimate low
---
## _SET_PED_PLAYER_ALLY

```c
// 0x6FFAB5DFE61D6A06
void _SET_PED_PLAYER_ALLY(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD83D0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: bit 8 of +0x4c in ped comp 0x40; on true registers the ped for a hash list (143b2c500). gamemodes sets it with vehicle twin _SET_VEHICLE_IS_PLAYER_ALLY, blocked responses, rel_player_ally; cleared on release."
}
```
