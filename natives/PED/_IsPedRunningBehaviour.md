---
ns: PED
aliases: ["IS_PED_RUNNING_MELEE_TASK"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_PED_RUNNING_BEHAVIOUR

```c
// 0x72CA8A3B6BECD283
BOOL _IS_PED_RUNNING_BEHAVIOUR(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD1830",
 "calls": 205,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns bit +0x5a1&1 of the ped's behaviour component (SharedBy50 resolver); scripts use it as the no-filter form of 0x5342057DE5A227FD and pair it with _GET_IS_PED_IN_DISPUTE_WITH_PED."
}
```
