---
ns: SCRIPT
aliases: ["_WORLD_STATE_SCRIPT_CAN_REQUEST"]
confidence: rage.tools estimate low
---
## _WORLD_STATE_SET_ACTIVE

```c
// 0x79E95F6C9DC103FC
BOOL _WORLD_STATE_SET_ACTIVE(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CDA070",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: world-state lookup (0x14a9516a8) then 1438043f0(entry,&state,5,0): if no higher priority bit is set, appends state to list +0x90 and returns 1. Scripts call it as an action and as !_WORLD_STATE_IS_ACTIVE && !x before RELEASE_REQUEST."
}
```
