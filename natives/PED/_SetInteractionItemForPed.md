---
ns: PED
aliases: ["_SET_ITEM_COUNT_FOR_PED", "_SET_INTERACTION_ANIM_NODE"]
confidence: rage.tools estimate low
---
## _SET_INTERACTION_ITEM_FOR_PED

```c
// 0xB6F2FCB5C3519AD7
void _SET_INTERACTION_ITEM_FOR_PED(Ped p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BD7370",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: finds the ped's interaction task (type 13, finder 140e34740 shared with _HANDOVER_ITEM_TO_PED) and stores the int pair through 142fec7d0; shared.cs passes f_10/f_14 of an inventory change entry. Sorts _SET_INTENSITY_..<x<_SET_KNOCKED_.."
}
```
