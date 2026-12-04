---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_FORCE_LAW_IGNORE_PED

```c
// 0x8A9EF83DB9739893
void _SET_FORCE_LAW_IGNORE_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90560",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: writes the bool to byte +0x5de0 of the ped law component (shared with _CLEAR_CRIME_RECORD_FOR_PED); set on player/combat peds, cleared at mission end; copscatter pairs it with 0x3F4D. Sorts _SET_EXPLOSIVE_AMMO_CHEAT < x < _SET_FORCE_PLAYER_*."
}
```
