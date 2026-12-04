---
ns: TASK
aliases: ["_TASK_USE_SCRIPTED_DYNAMIC_BEHAVIOUR"]
confidence: rage.tools iter1-high
---
## _TASK_USE_SCHEDULE

```c
// 0x71D00491649F6893
void _TASK_USE_SCHEDULE(Ped p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044C8C90",
 "calls": 776,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x044C8C90->0x044dc4b0: ScriptTaskTypes[0xc4] (0x63F1FE5E=SCRIPT_TASK_USE_SCHEDULE); resolves dynamic schedule hash (compounds/dynamic/* in 776 calls) and optional bool setting +0x430=1; sorts directly after _TASK_USE_SCHEDULE_SET."
}
```
