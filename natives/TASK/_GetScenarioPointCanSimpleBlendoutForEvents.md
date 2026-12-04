---
ns: TASK
aliases: ["_GET_SCENARIO_POINT_CURRENT_FLAG_FOR_PED"]
confidence: rage.tools iter1-medium
---
## _GET_SCENARIO_POINT_CAN_SIMPLE_BLENDOUT_FOR_EVENTS

```c
// 0xCEB14B6206CCE4C5
BOOL _GET_SCENARIO_POINT_CAN_SIMPLE_BLENDOUT_FOR_EVENTS(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445EF30",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x0445EF30->0x044834a0 reads ped scenario info +0x34 bit 5 = bit 101 of CScenarioInfoFlags (+0x28), schema enum DoSimpleBlendoutForEvents, returning true if no scenario (2/1). bankheistprepcartelkidnap.cs:26555 before TASK_ENTER_ANIM_SCENE; fits At..Di window."
}
```
