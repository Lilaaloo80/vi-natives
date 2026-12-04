---
ns: PED
aliases: ["_SET_PED_GESTURE_GROUP"]
confidence: rage.tools iter1-medium
---
## _SET_PED_ITEM_INTERACTION_OVERRIDE

```c
// 0x62B93B18D3732493
void _SET_PED_ITEM_INTERACTION_OVERRIDE(Ped p0, Any p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x044C3990",
 "calls": 4,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "0x044C3990->0x044edab0: writes/clears 64-bit hash (+0x50), bool (+0x5c), and game time (+0x58) on ped inventory/item sub-object *(SharedBy24_SetAmmoInClip+0x40); 5/0 cells, does not touch gesture slot 0x21; NOT SET_PED_GESTURE_GROUP."
}
```
