---
ns: TASK
aliases: ["_CLEAR_HANDOFF_ITEMSET_TARGET"]
confidence: rage.tools estimate low
---
## _CLEAR_HANDOFF_OBJECT_FOR_POINT

```c
// 0x36EB3900A8A0EB2F
BOOL _CLEAR_HANDOFF_OBJECT_FOR_POINT(Any p0, Any p1, Object p2, int p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x0445CCF0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "LOW: scenario point record from map 14ab5d000 + resolved object -> 1433ee5b0 under the point lock 149df7ad8, returns its bool. Called after TASK_CARRIABLE on the carriable before a sequence that uses the point. Window CLEAR_FOCUS..CLEAR_HD_AREA."
}
```
