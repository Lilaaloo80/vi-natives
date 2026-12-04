---
ns: ENTITY
aliases: ["_SET_PROP_IS_HEAVY"]
confidence: rage.tools iter1-medium
---
## _SET_PORTABLE_ENTITY_DROPPABLE

```c
// 0xCA831A2D6C5430B0
void _SET_PORTABLE_ENTITY_DROPPABLE(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15C70",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C15C70->143c241b0 gets/creates comp 0x2f (140adfbd0/14052a0c0), sets bit 2 of +0x10 and notifies listener(comp+0x18,2); overpassidiots/cubanintro/saharadelivery clear beside 0x0AFE & _SET_ENTITY_CARRYING_FLAG; not SET_PICK_UP_BY_CARGOBOB_DISABLED."
}
```
