---
ns: TASK
aliases: ["_KEEP_PED_TASK", "_KEEP_PED_ROUTE_PAUSED"]
confidence: rage.tools iter2-medium
---
## _LEAD_AND_CONVERSE_SET_PAUSED

```c
// 0xB6B00B5C2A0CCECA
void _LEAD_AND_CONVERSE_SET_PAUSED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C1090",
 "calls": 237,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Finds the ped's lead-and-converse task 0xDE (shared with _UPDATE_TASK_LEAD_AND_CONVERSE_*) and writes the bool to +0x1C0; scripts pass 1 when the player lags or waypoint progress >= 7, 0 when close. Paired getter 0x7CB0; noun 'paused' inferred."
}
```
