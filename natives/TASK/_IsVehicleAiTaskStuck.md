---
ns: TASK
aliases: ["_IS_VEHICLE_AI_TASK_ACTIVE", "_IS_VEHICLE_AI_TASK_STALLED"]
confidence: rage.tools iter2-medium
---
## _IS_VEHICLE_AI_TASK_STUCK

```c
// 0xB574C7AA735A086D
BOOL _IS_VEHICLE_AI_TASK_STUCK(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0C00",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Vehicle task 0x1DB: true when >5000 ms since its +0x2ac stamp or float +0xd8 passes a threshold; story fails with 7 like _IS_VEHICLE_STUCK_ON_SHORE and clears its stuck flag when false and speed >= 2. Sorts before _IS_VEHICLE_RUNNING_SCRIPT_TASK."
}
```
