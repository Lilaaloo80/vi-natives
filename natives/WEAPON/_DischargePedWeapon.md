---
ns: WEAPON
confidence: rage.tools iter2-medium
---
## _DISCHARGE_PED_WEAPON

```c
// 0xFA8A33A686CE9E58
BOOL _DISCHARGE_PED_WEAPON(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A80B70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Needs the weapon manager, then 1425571c0(ped,0,0,0) takes the equipped weapon, checks clip ammo and starts a use-weapon task (shared with TASK_RELOAD_WEAPON/_TASK_USE_WEAPON), returns success; motelambulance fires it on a timer. Sorts DisableWeapon..DoAny"
}
```
