---
ns: WEAPON
aliases: ["_IS_WEAPON_OFFENSIVE_MELEE"]
confidence: rage.tools estimate low
---
## _IS_WEAPON_NON_PROJECTILE

```c
// 0xFE84299D7CB33EB1
BOOL _IS_WEAPON_NON_PROJECTILE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8B3D0",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: first attack (+0x110)->+0x10->+0x1c == 2 and not the 0xC76F bit (info+0x362&0x20), same pattern as _IS_WEAPON_NON_THROWN; bankheistfinale counts it as a loadout slot; scripts treat it as armed. Between _IS_WEAPON_NON_LETHAL and _NON_THROWN."
}
```
