---
ns: TASK
confidence: rage.tools estimate low
---
## _CLEAR_PED_REACTION_TASK

```c
// 0xE4F44DDCE5829C34
void _CLEAR_PED_REACTION_TASK(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044BD470",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ped task tree +0x650: if the response slot holds task type 0x192, aborts it at priority 3 (abort path shared with CLEAR_PED_SECONDARY_TASK); called around decision-maker overrides and right before TASK_REACT. Sorts before CLEAR_PED_SECONDARY_TASK."
}
```
