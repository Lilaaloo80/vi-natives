---
ns: PED
aliases: ["_SET_PED_COMBAT_CONFIG"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PED_COMBAT_GOAL

```c
// 0x8CC3E571D2F493D1
void _SET_PED_COMBAT_GOAL(Ped p0, int goal);
```

## Parameters
* **p0**:
* **goal**:

## Research
```json
{
 "rva": "0x03CD7B40",
 "calls": 90,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "looks the hash up in a definition map, checks it applies to the ped and stores it on combat component (+0x1be0); 0x36E7F7BD calls it then compares PED._GET_PED_COMBAT_GOAL(ped) with the same value."
}
```
