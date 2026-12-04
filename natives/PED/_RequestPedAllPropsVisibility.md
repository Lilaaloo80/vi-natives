---
ns: PED
aliases: ["_REQUEST_PED_DETACH_ALL_PROPS"]
confidence: rage.tools iter2-medium
---
## _REQUEST_PED_ALL_PROPS_VISIBILITY

```c
// 0x4C1B2FDA9FA72AB4
void _REQUEST_PED_ALL_PROPS_VISIBILITY(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C119D0",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Up to 6 carried objects of the ped: task-held item sets +0x53|0x40, else 141bd34a0 sets render flag bit22/clears bit23 per requester; undone by _RESET_ALL_PED_PROPS_VISIBILITY (0xCAFC). Order forces Request(G..S) vs Reset(A..E)"
}
```
