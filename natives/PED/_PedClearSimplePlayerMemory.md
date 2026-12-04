---
ns: PED
aliases: ["_PED_CHANGE_MOOD"]
confidence: rage.tools exe-ghidra-medium
---
## _PED_CLEAR_SIMPLE_PLAYER_MEMORY

```c
// 0x302FF9A2AA99315B
void _PED_CLEAR_SIMPLE_PLAYER_MEMORY(Ped p0, int memoryType);
```

## Parameters
* **p0**:
* **memoryType**:

## Research
```json
{
 "rva": "0x04BD2EC0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "For a ped with component 0x33, zeroes counter [index] (< 0x47) of the +0x1088 array; reaches FUN_140dd3320 shared only with _PED_SET_SIMPLE_PLAYER_MEMORY. Scripts clear 55 and 15 on a tagged ped next to _0xBCFB5D1318C82A0E(ped, player, ms)."
}
```
