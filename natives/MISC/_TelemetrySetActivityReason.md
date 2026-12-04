---
ns: MISC
confidence: rage.tools estimate low
---
## _TELEMETRY_SET_ACTIVITY_REASON

```c
// 0x8AD855D3DD3A1589
void _TELEMETRY_SET_ACTIVITY_REASON(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044CAE80",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf, stores the hash in global 0x1476d1888. story000 passes Hash(\"forced\") as default when a goal/activity ends (after DEACTIVATE_GOAL_CONTEXT). Between _TELEMETRY_MOVE_SET_MODE and _TELEMETRY_SET_CHAPTER."
}
```
