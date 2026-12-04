---
ns: TASK
aliases: ["_IS_PED_ITEM_INTERACTION_IN_RANGE"]
confidence: rage.tools exe-ghidra-medium
---
## _TASK_CHECK_ITEM_INTERACTION_STATE

```c
// 0xFE7761FB8EF77B8C
BOOL _TASK_CHECK_ITEM_INTERACTION_STATE(Ped p0, Any* criteria);
```

## Parameters
* **p0**:
* **criteria**:

## Return value

## Research
```json
{
 "rva": "0x044BCE90",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "ped's item interaction (144f3e9a0); tests phase +0xd8 against min/max, clip value against f2/f3, flag bits of the struct against interaction state +0x3f0 and CAN_START_ITEM_INTERACTION helper; scripts pass a zeroed 5-cell struct with flags=4"
}
```
