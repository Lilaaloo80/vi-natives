---
ns: PED
aliases: ["_RESET_PED_AFFLICTION"]
confidence: rage.tools iter1-medium
---
## _RESET_EFFECT_LEVEL_FOR_PED

```c
// 0x6A46AA81E4012DFB
void _RESET_EFFECT_LEVEL_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD4BF0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BD4BF0->FUN_145e8eee0 resets slot (bool|0xc) (12/13, stride 0x150) via vfunc +0x50 on drunkness/effect comp (SharedBy11_SetPedDrunkness); resetter twin of 0x04BD6920 _SET_EFFECT_LEVEL_FOR_PED, called with 1/0 after _RESET_PED_DRUNKNESS. Not clipset."
}
```
