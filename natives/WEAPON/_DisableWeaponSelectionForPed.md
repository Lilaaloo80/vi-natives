---
ns: WEAPON
aliases: ["_DISABLE_WEAPONS_FOR_PED"]
confidence: rage.tools exe-ghidra-medium
---
## _DISABLE_WEAPON_SELECTION_FOR_PED

```c
// 0x91C88489A4B3C205
void _DISABLE_WEAPON_SELECTION_FOR_PED(Ped p0, BOOL instant, int p2);
```

## Parameters
* **p0**:
* **instant**:
* **p2**:

## Research
```json
{
 "rva": "0x04A80B10",
 "calls": 231,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "144ab6100(0,...) sets bit 25 of +0x10 in ped component 144eda820 and issues a weapon-state request (holster); twin 0xF3EC1BE581569450 clears it and scripts call that when _IS_WEAPON_SELECTION_DISABLED_FOR_PED is true; 231 sites."
}
```
