---
ns: PED
aliases: ["_SET_PED_KEEP_ANIM_SCENE"]
confidence: rage.tools estimate low
---
## _SET_PED_KEEP_PARTNER_MOTION

```c
// 0xBFAF3D9680FAF84A
void _SET_PED_KEEP_PARTNER_MOTION(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD9560",
 "calls": 53,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: motion comp: allocates the partner/interaction object at +0x1dc0 (bound by _SET_PARTNER_PED_TARGET, read by _GET_ENTITY_PED_IS_INTERACTING_WITH) for non-players, then vfunc +0x38(bool); club dancefloor and pairing scripts toggle it."
}
```
