---
ns: TASK
aliases: ["_IS_WORLD_SCENARIO_ACTIVE_FOR_PED", "_IS_WORLD_ROUTE_PAUSED_FOR_PED"]
confidence: rage.tools estimate low
---
## _LEAD_AND_CONVERSE_GET_IS_WAITING

```c
// 0x7CB0E71ADB135764
BOOL _LEAD_AND_CONVERSE_GET_IS_WAITING(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C1030",
 "calls": 120,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: ped task 0xDE (the lead-and-converse task _UPDATE_TASK_LEAD_AND_CONVERSE_DATA/SPEEDS resolve) is in state 2 (+0xD0 bits 18..24); scripts then toggle 0xB6B0 by player distance. 'waiting' for state 2 is a guess. Sorts > _IS_WORLD_ITEM_USED_BY_PED."
}
```
