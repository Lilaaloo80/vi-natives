---
ns: WEAPON
aliases: ["_GET_PROJECTILE_OWNED_BY_PED", "_GET_PROP_CARRIED_BY_PED"]
confidence: rage.tools iter2-medium
---
## _GET_PROJECTILE_LAUNCHED_BY_PED

```c
// 0x45C31B9F8782A497
Entity _GET_PROJECTILE_LAUNCHED_BY_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A857D0",
 "calls": 9,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "Scans the projectile pool 0x1499aaf70 (shared with EXPLODE_PROJECTILES, _REMOVE_ALL_PROJECTILES_OWNED_BY_PED) for an entry owned by the ped and stamped last frame, returns its object; scripts then read its position. GetPref < x < GetProp."
}
```
