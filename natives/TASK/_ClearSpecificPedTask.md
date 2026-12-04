---
ns: TASK
confidence: rage.tools estimate low
---
## _CLEAR_SPECIFIC_PED_TASK

```c
// 0x8D9A217ED906DA86
void _CLEAR_SPECIFIC_PED_TASK(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD760",
 "calls": 48,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: when ped component 0x47 flag +0x11&8, finds task type 0x156 in tree +0x650 and aborts it (140481d80, priority 0); scripts call it beside CLEAR_PED_TASKS/_CLEAR_SCRIPT_TASK before retasking. Task unidentified; window CLEAR_SEQUENCE_TASK.."
}
```
