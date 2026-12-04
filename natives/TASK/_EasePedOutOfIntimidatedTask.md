---
ns: TASK
aliases: ["_EARLY_EXIT_PED_TASK", "_EASE_OUT_PED_ANIM_TASK"]
confidence: rage.tools estimate low
---
## _EASE_PED_OUT_OF_INTIMIDATED_TASK

```c
// 0xBFB78EEC4A400596
void _EASE_PED_OUT_OF_INTIMIDATED_TASK(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BDDA0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: finds task 0x16E and sets exit flag 1 (true) or 0x80 in +0x2f0; scripts pass (ped,1) as the scene ends. Was _END_..: End sorted after next 0x6F95 _EASE_PED_OUT_OF_SCENARIO..; Ease..Intimidated fits DuplicateMessages<x<EasePedOutOfS."
}
```
