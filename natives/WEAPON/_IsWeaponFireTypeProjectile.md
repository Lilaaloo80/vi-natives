---
ns: WEAPON
confidence: rage.tools estimate low
---
## _IS_WEAPON_FIRE_TYPE_PROJECTILE

```c
// 0x0D4F891477B49152
BOOL _IS_WEAPON_FIRE_TYPE_PROJECTILE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8B0D0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: weapon info data +0x30 == 4; the same field _REMOVE_ALL_PED_WEAPONS_OF_CATEGORY compares (scripts pass 1,2,3). Listed with binoculars, fishing rod, molotov, 0xB83C. Between _IS_WEAPON_CONCEALABLE and _IS_WEAPON_HEAVY; enum value meaning unproven."
}
```
