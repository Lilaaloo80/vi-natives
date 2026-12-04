---
ns: PED
confidence: rage.tools iter1-medium
---
## _SET_PED_MELEE_ABILITY

```c
// 0x0B0B2E48F90A640D
void _SET_PED_MELEE_ABILITY(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD9AE0",
 "calls": 18,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BD9AE0->0x04BE0AF0->0x00D5D590 stores hash at melee comp +0x10850 (0->0x0251DF52), sets dirty bit 2 (+0x10DAC), updates IK key 0x64C90359 (DEFAULT/Weak/average/strong); sorts before _SET_PED_MELEE_ACTION_DISABLE_FLAG; not SET_PED_MIN_GROUND_TIME_FOR_STUNGUN."
}
```
