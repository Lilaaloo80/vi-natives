---
ns: PED
aliases: ["_SET_AMBIENT_PED_DENSITY_MULTIPLIER_THIS_FRAME"]
confidence: rage.tools iter1-medium
---
## _SET_WANDERING_PED_DENSITY_MULTIPLIER_THIS_FRAME

```c
// 0x1DF591DA54F2AAC0
void _SET_WANDERING_PED_DENSITY_MULTIPLIER_THIS_FRAME(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BDBD40",
 "calls": 29,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BDBD40->0x04BDF080 applies vminss to global float 0x146DD5888 (third per-frame ped density multiplier beside SET_PED_DENSITY_MULTIPLIER_THIS_FRAME & SET_SCENARIO_PED_DENSITY_MULTIPLIER_THIS_FRAME in airportheistarmouredtruck.cs); fits SetWalk..SetWeaponGroup window. [RDR2 same native: _SET_AMBIENT_PED_DENSITY_MULTI"
}
```
