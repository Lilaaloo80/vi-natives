---
ns: WEAPON
confidence: rage.tools iter2-medium
---
## _CONCEAL_PED_WEAPON

```c
// 0x4EE5B0CDE747CC22
void _CONCEAL_PED_WEAPON(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7FE90",
 "calls": 116,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Ped weapon manager 1450e1520 -> 141a899a0 holster request {bool?0:2, 3} with three flags set (_HIDE_PED_EQUIPPED_WEAPONS issues the same request, other flag); 116 sites, (ped,1) after cutscenes. Window ClearWaterEffectAreas..ConnectIdPair"
}
```
