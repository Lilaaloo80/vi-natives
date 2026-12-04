---
ns: ENTITY
confidence: rage.tools estimate low
---
## _ENSURE_ENTITY_IS_HIGH_PRIORITY

```c
// 0x7CD027BC15860A21
void _ENSURE_ENTITY_IS_HIGH_PRIORITY(Entity p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C08000",
 "calls": 189,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: entity component 0x1d (created on demand; same component as _SET_ENTITY_FOOTPATH_TRAIL_VISIBLE bit 7) byte +0x28 bit0 = toggle, bit1 = !p2; 189 calls, (veh/ped,1,1) on key mission entities, (e,0,0) in cleanup. Window END_SKIDMARK_DECALS..FORCE_ENTITY_*."
}
```
