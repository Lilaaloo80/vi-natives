---
ns: PED
aliases: ["SET_PED_CAN_BE_DRAGGED_OUT"]
confidence: rage.tools estimate low
---
## _SET_PED_CAN_BE_PULLED_OUT_OF_VEHICLE

```c
// 0x7407071E26401238
void _SET_PED_CAN_BE_PULLED_OUT_OF_VEHICLE(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD8070",
 "calls": 143,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: demoted official: DRAGGED_OUT sorts before INCAPACITATED (0x2753, behaviour-backed) and _LASSOED yet sits after both. Sets ped flag +0xe48 bit42 = !toggle, same guard as 0x2088; scripts: vehicle guards, hidden robbery ped. Keeps the drag-out sense."
}
```
