---
ns: SCRIPT
aliases: ["_SET_CURRENT_STATE_OF_SCRIPT_RESOURCE"]
confidence: rage.tools estimate low
---
## _SET_CURRENT_ACTIVITY_STATE

```c
// 0xE75D1448FD3B5770
BOOL _SET_CURRENT_ACTIVITY_STATE(Entity p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C12BC0",
 "calls": 8,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: finds current script's resource type 0x4C with this 16-byte handle, object class 0x33ba0025, writes hash to +0x154; robbery script passes Hash(finished) after REMOVE_SHOCKING_EVENT. Exec order forces < _SET_CURRENT_GOAL_CONTEXT"
}
```
