---
ns: TASK
aliases: ["_TASK_VEHICLE_SAIL_WITHIN_SCRIPT_AREA"]
confidence: rage.tools iter2-medium
---
## _TASK_VEHICLE_SEARCH_SCRIPT_AREA

```c
// 0xA7AB46F8C7289882
void _TASK_VEHICLE_SEARCH_SCRIPT_AREA(Ped p0, Vehicle p1, float p2, int p3, int p4, float p5, float p6, float p7, float p8, float p9, BOOL p10);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:
* **p8**:
* **p9**:
* **p10**:

## Research
```json
{
 "rva": "0x044CA1D0",
 "calls": 6,
 "arg_cells": 13,
 "return_cells": 0,
 "evidence": "Boat types (+0xFA 9..11) only; resolves a script area (SCRIPT._TAG_GET_AREA) and builds the task with the same ctor 1418295D0 as _TASK_VEHICLE_SEARCH_AREA (sail globals 0x14A955050). Smuggler scripts pass a pilot, his vehicle, 2048 and the area."
}
```
