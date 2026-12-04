---
ns: LAW
confidence: rage.tools estimate low
---
## _SET_ALL_LAW_IGNORE_PED

```c
// 0x3DB4761858FD0535
void _SET_ALL_LAW_IGNORE_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E8FE00",
 "calls": 25,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 18 of ped law component +0x10 (sibling bits: 20 _SET_ALL_POLICE_IGNORE_PED, 26 _SET_LAW_IGNORE_PED, 27 _SET_ALL_PEDS_IGNORE_PED_CRIMES); set on player beside CLEAR_PLAYER_WANTED_LEVEL. Window RETAIN_ENTITY_IN_INTERIOR..SET_ALL_NEUTRAL_*."
}
```
