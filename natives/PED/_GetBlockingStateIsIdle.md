---
ns: PED
aliases: ["_GET_CAN_PED_RELOAD"]
confidence: rage.tools estimate low
---
## _GET_BLOCKING_STATE_IS_IDLE

```c
// 0x0C76704333786CA0
BOOL _GET_BLOCKING_STATE_IS_IDLE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A822B0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: needs the ped's weapon inventory and weapon object, then returns 1417b34a0(ped,0,0,0)==1, a state of the ped item/sports comp (+0x60..+0x6c, 2 when absent); story000 polls it after CLEAR_PED_TASKS. Sorts _GET_BEST_ROUTE_* < x < _GET_BOARDING_*."
}
```
