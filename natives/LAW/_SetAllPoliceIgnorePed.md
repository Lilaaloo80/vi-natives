---
ns: LAW
confidence: rage.tools iter1-medium
---
## _SET_ALL_POLICE_IGNORE_PED

```c
// 0xCC94A82A03884C23
void _SET_ALL_POLICE_IGNORE_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E8FFC0",
 "calls": 94,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03E8FFC0->0x03E96EA0 resolves ped and sets bit 20 of ped law component +0x10 flags. 94 calls toggle on PLAYER_PED_ID beside CLEAR_PLAYER_WANTED_LEVEL & _SET_WANTED_ACTION_INHIBITED_BY_SCRIPT. Not SET_ALL_NEUTRAL_RANDOM_PEDS_FLEE. Window SET_ALL_NEUTRAL..SET_ALL_RANDOM"
}
```
