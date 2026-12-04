---
ns: MISC
aliases: ["_ADD_TURF_ACTIVITY_PROGRESS"]
confidence: rage.tools iter1-medium
---
## _ADD_TURF_TASK_PROGRESS

```c
// 0x2193BF6A96393F03
void _ADD_TURF_TASK_PROGRESS(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C050A0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C050A0->0x03c37c20 adds delta to compound task counter (0x142afa460/550), clamps to max +0x10, posts events 2/3 via 0x14270b370; called after 0x5817 in 0x36E7F7BD.cs. Not ADD_TACTICAL_NAV_MESH_POINT; fits ADD_SHOCKING_EVENT_FOR_ENTITY..ADD_VEG_MODIFIER_SPHERE."
}
```
