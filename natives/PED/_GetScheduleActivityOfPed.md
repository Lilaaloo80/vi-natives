---
ns: PED
confidence: rage.tools estimate low
---
## _GET_SCHEDULE_ACTIVITY_OF_PED

```c
// 0xCBF4A825090C5505
int _GET_SCHEDULE_ACTIVITY_OF_PED(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCE650",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped's schedule (task 0x78 record in pool 0x149e24cc0 of _TASK_USE_SCHEDULE_SET, else perschar record) -> returns **(+0x10) id; script ORs it with PED_HAS_USE_SCENARIO_TASK as a busy test; sorts ScheduleActive..ScheduleCurrent"
}
```
