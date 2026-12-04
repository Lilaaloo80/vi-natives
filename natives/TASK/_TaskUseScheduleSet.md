---
ns: TASK
aliases: ["_TASK_USE_SCRIPTED_DYNAMIC_SCHEDULE"]
confidence: rage.tools iter1-high
---
## _TASK_USE_SCHEDULE_SET

```c
// 0x7BB997E1B75ED3F8
void _TASK_USE_SCHEDULE_SET(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C8C30",
 "calls": 45,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044C8C30->0x044dc6a0: ScriptTaskTypes[0xc5] (0x5BB77759=SCRIPT_TASK_USE_SCHEDULE_SET); looks up scheduleSetHash via FUN_1412c2690 (shared with _SET_PERSCHAR_SCRIPT_SCHEDULE_SET); sorts directly before _TASK_USE_SCHEDULE."
}
```
