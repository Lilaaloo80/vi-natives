---
ns: PED
aliases: ["_GET_DAMAGE_TYPE_FLAG"]
confidence: rage.tools r1-medium
---
## _GET_DAMAGE_TYPE_PROOF_FOR_PED

```c
// 0xF2068B9D18FB0D3D
BOOL _GET_DAMAGE_TYPE_PROOF_FOR_PED(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCAB30",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Reads bit2 of damage-modifier entry +0xE8+type*0xC (type<19). Setter 0xBB57 must sort after _SET_DAMAGE_TYPE_OFFENSE_ENABLED, so IMMUNITY cannot be its noun; PROOF fits get/set/reset. Fits GET_DAMAGE_MODIFIER_FOR_DAMAGE_TYPE<x<GET_ENTITY_PED."
}
```
