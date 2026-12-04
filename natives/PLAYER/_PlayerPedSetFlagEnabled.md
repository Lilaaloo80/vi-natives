---
ns: PLAYER
confidence: rage.tools estimate low
---
## _PLAYER_PED_SET_FLAG_ENABLED

```c
// 0x33C12DA87A6E1196
void _PLAYER_PED_SET_FLAG_ENABLED(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045044E0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: stores !toggle in bit 0 of player ped component +0x1008; arcade survivor passes !p3 beside SET_CREATE_RANDOM_COPS(!p3), SET_ALLOW_ANY_WEAPON_DROP(!p3). Bit meaning unknown; rva between PLAYER_PED_ID and _PLAYER_SET_BREATH_*."
}
```
