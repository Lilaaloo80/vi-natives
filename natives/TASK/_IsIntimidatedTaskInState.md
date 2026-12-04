---
ns: TASK
aliases: ["_IS_INTIMIDATED_PED_IN_STATE", "_HAS_PED_INTIMIDATION_STATE"]
confidence: rage.tools iter1-medium
---
## _IS_INTIMIDATED_TASK_IN_STATE

```c
// 0xAE84EAB9CE6D3355
BOOL _IS_INTIMIDATED_TASK_IN_STATE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044C0300",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x044C0300->0x044f42a0: ped task 0x16E (ScriptTaskTypes 106 SCRIPT_TASK_INTIMIDATED), returns *(int*)(task+0x320)==state; paired 10x with _TASK_INTIMIDATED_2 in flashrobbery/airportheistbondbus. Not IS_EMOTE_TASK_RUNNING. Fixed from _HAS_* to IS_* to fit window."
}
```
