---
ns: ENTITY
aliases: ["_SET_PROP_TWO_HANDED"]
confidence: rage.tools iter1-medium
---
## _SET_PORTABLE_ENTITY_STEALABLE

```c
// 0x0AFE63CD19E102C4
void _SET_PORTABLE_ENTITY_STEALABLE(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15CD0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C15CD0->143c240c0 gets/creates comp 0x2f (140adfbd0/14052a0c0), sets bit 0 of +0x10 and notifies listener(comp+0x18,0); cubanintro/overpassidiots clear beside 0xCA83 & _SET_ENTITY_CARRYING_FLAG; not SET_PICK_UP_BY_CARGOBOB_DISABLED."
}
```
