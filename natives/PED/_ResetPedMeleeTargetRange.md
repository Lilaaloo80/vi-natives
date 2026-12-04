---
ns: PED
aliases: ["_RESET_PED_MELEE_RANGE"]
confidence: rage.tools iter2-high
---
## _RESET_PED_MELEE_TARGET_RANGE

```c
// 0x70B54640DE6D2450
void _RESET_PED_MELEE_TARGET_RANGE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD4FF0",
 "calls": 23,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Melee component: zeroes +0x10D9C and clears dirty bit 0x800 of +0x10DAC; _SET_PED_MELEE_TARGET_RANGE writes the same float and sets that bit; script sets range 15 in one branch and calls this in the other; sorts ResetPedMax..ResetPedMental"
}
```
