---
ns: PED
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_PED_MELEE_ACTION_DISABLE_FLAG

```c
// 0x5117488EEC420EA9
void _CLEAR_PED_MELEE_ACTION_DISABLE_FLAG(Ped p0, int flag);
```

## Parameters
* **p0**:
* **flag**:

## Research
```json
{
 "rva": "0x04BC7F50",
 "calls": 363,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(ped, flag): clears one bit of the 64-bit set at +0x610 of the melee/brawl component and updates dirty bit 0x8000; set twin is _SET_PED_MELEE_ACTION_DISABLE_FLAG; scripts pair it with CLEAR_PED_TARGET_ACTION_DISABLE_FLAG per flag"
}
```
