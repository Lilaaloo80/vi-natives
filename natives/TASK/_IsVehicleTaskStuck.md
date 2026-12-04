---
ns: TASK
aliases: ["_IS_VEHICLE_TASK_FLAG_SET", "_IS_VEHICLE_STUCK_ON_SHORE"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_TASK_STUCK

```c
// 0x3A8E5347150E48E1
BOOL _IS_VEHICLE_TASK_STUCK(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0D20",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: drive-to-destination task 0x1CE (as _TASK_VEHICLE_IS_DRIVING_TO_DESTINATION) +0x2d8 bit0; scripts treat it as a failure beside IS_VEHICLE_STUCK_TIMER_UP and before _IS_VEHICLE_AI_TASK_STALLED. Meaning of the bit guessed"
}
```
