---
ns: STATS
confidence: rage.tools iter1-medium
---
## _STAT_COMBAT_PED_DAMAGED_BY_WEAPON

```c
// 0xB69A3A0D00B0BF4C
void _STAT_COMBAT_PED_DAMAGED_BY_WEAPON(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04463520",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04463520->0x0447cfb0->0x141bd1440 resolves ped, builds damage record (vtable 0x1461c0200, flags 0x180, weaponHash), validates category 0x4c9ef866 and posts to stats pool 0x148568a78. bankheistfinale passes tagged ped + GET_CURRENT_PED_WEAPON; sorts Clear..Drone."
}
```
