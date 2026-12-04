---
ns: TASK
aliases: ["_IS_GREETING_POSSIBLE"]
confidence: rage.tools estimate low
---
## _IS_HANDOVER_POSSIBLE

```c
// 0xAE3B9966F92561B0
BOOL _IS_HANDOVER_POSSIBLE(Ped p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044BFEA0",
 "calls": 3,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: 1436c4870(ped,other)==1, a reason-code validator (distance, boat, parachute, vehicle, flags). story000 checks switch partner vs player before handing the item in hand (with 0x1D67 modes 1/3). Sorts _IS_DRIVE_..<x<_IS_IDLE_.."
}
```
