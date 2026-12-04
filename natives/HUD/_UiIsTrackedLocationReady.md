---
ns: HUD
aliases: ["_IS_ASSIGNED_SLOT_READY", "_IS_UI_TRACKED_LOCATION_READY"]
confidence: rage.tools iter1-medium
---
## _UI_IS_TRACKED_LOCATION_READY

```c
// 0xBC8E9CF06B508AA4
BOOL _UI_IS_TRACKED_LOCATION_READY(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044CC4B0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x044CC4B0->FUN_1444d15f0 looks up locationId via FUN_14092eba0 in map/blip manager 140c1a840 (DAT_14999abd0) and checks (+0x114 & 3)==3; shared.cs gets id from _GET_ASSIGNED_LOCATION_SLOT_ID, checks this(), then clones blip via MAP::_BLIP_CLONE; sits in UI_IS_* block."
}
```
