---
ns: WEAPON
aliases: ["_SET_PED_INFINITE_AMMO_ALL_WEAPONS"]
confidence: rage.tools iter1-medium
---
## _SET_PED_INVENTORY_INFINITE_AMMO

```c
// 0xB97496400434A90C
void _SET_PED_INVENTORY_INFINITE_AMMO(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A90BD0",
 "calls": 180,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A90BD0 (3/0): resolves Ped inventory 0x1404dd470 and writes obfuscated all-weapons infinite-ammo byte +0x44c (+0x44d key), between SET_PED_INFINITE_AMMO (0x04A90B70) and SET_PED_INFINITE_AMMO_CLIP (0x04A90C30); renamed to fit SET_PED_INFINITE_AMMO..SET_PICKUP_*."
}
```
