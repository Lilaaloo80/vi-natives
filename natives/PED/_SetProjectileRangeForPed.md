---
ns: PED
aliases: ["_SET_PROXIMITY_RANGE_FOR_PED"]
confidence: rage.tools estimate low
---
## _SET_PROJECTILE_RANGE_FOR_PED

```c
// 0x70D4F90A3421A63B
void _SET_PROJECTILE_RANGE_FOR_PED(Ped p0, Hash p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BDB320",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped comp 0x20 hash->float map +0x2c8/+0x2d0, value 0..2000. Key 0x517AB3F0 is a weapon/projectile type (HAS_PED_GOT_WEAPON, REMOVE_ALL_PROJECTILES_OF_TYPE); scripts pass 50/150. Sorts after _SET_PROFILE_HASH_FOR_PED."
}
```
