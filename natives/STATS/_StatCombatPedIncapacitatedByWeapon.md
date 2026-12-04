---
ns: STATS
confidence: rage.tools iter1-medium
---
## _STAT_COMBAT_PED_INCAPACITATED_BY_WEAPON

```c
// 0xF35BC47A65EE8036
void _STAT_COMBAT_PED_INCAPACITATED_BY_WEAPON(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04463580",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04463580->0x0447ce50->0x141b93300 resolves ped, ensures comp 0x15, checks/sets bit 2 of comp+0x13 (shared with _STAT_BLOCK_PED_TRACKING) using incap helper 0x1452f7180. bankheistprepcartelkidnap passes Hash('weaponspec_alligator_default') 5x; sorts after Damaged before Drone."
}
```
