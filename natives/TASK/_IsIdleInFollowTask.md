---
ns: TASK
confidence: rage.tools estimate low
---
## _IS_IDLE_IN_FOLLOW_TASK

```c
// 0x1232269F0A2039BD
BOOL _IS_IDLE_IN_FOLLOW_TASK(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BFF50",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: finds task 0xDD (follow-and-converse, cf _IS_PED_WITHIN_CONVERSE_AREA) in ped trees +0x650/+0x660, true when its state is 10..12; scripts then check partner distance to player. _IS_HANDOVER_POSSIBLE<x<_IS_IN_SCRIPTED_ACTION."
}
```
