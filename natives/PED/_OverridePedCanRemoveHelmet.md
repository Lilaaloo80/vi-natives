---
ns: PED
aliases: ["_OVERRIDE_PED_SPEECH_FLAG_50"]
confidence: rage.tools estimate low
---
## _OVERRIDE_PED_CAN_REMOVE_HELMET

```c
// 0x0F03683D848CC760
void _OVERRIDE_PED_CAN_REMOVE_HELMET(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF6F90",
 "calls": 76,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped component 144fa1860 +0xe48 bit 50 = !toggle; _TASK_PED_REMOVE_HELMET refuses while bit 50 is set. Missions pass 0 on setup, 1 on cleanup. Bit 51 twin is 4B84. Override* forced by neighbours."
}
```
