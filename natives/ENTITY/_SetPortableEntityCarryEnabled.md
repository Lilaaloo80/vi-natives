---
ns: ENTITY
aliases: ["_SET_PROP_CAN_BE_CARRIED"]
confidence: rage.tools iter1-medium
---
## _SET_PORTABLE_ENTITY_CARRY_ENABLED

```c
// 0x2A600D742A318BD9
void _SET_PORTABLE_ENTITY_CARRY_ENABLED(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15B90",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C15B90->143c24650 looks up comp 0x2f (140adfbd0) without creating, sets bit 5 of +0x10 and notifies listener(comp+0x18,5); overpassidiots.cs sets 1 beside 0x4A65/0xCA83/0x0AFE and _SET_ENTITY_CARRYING_FLAG; not SET_PICK_UP_BY_CARGOBOB_DISABLED."
}
```
