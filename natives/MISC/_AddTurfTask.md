---
ns: MISC
aliases: ["_ADD_TERRITORY_ACTIVITY", "_ADD_TURF_ACTIVITY"]
confidence: rage.tools iter1-medium
---
## _ADD_TURF_TASK

```c
// 0x581750061E0C2116
void _ADD_TURF_TASK(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C050F0",
 "calls": 26,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C050F0->0x03c37c10 validates task hash in compound def and inserts into active compound map +0x80/+0x88 (0x142afa5f0); compoundcriminaldrugkingpin.cs adds 2 tasks. Not ADD_TACTICAL_NAV_MESH_POINT; fits ADD_SHOCKING_EVENT_FOR_ENTITY..ADD_VEG_MODIFIER_SPHERE."
}
```
