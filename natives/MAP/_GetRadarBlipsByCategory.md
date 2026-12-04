---
ns: MAP
confidence: rage.tools estimate low
---
## _GET_RADAR_BLIPS_BY_CATEGORY

```c
// 0x85C1827BF34DD7A0
void _GET_RADAR_BLIPS_BY_CATEGORY(Any* p0, Any* p1, Any* p2, Any* p3, Any* p4, Any* p5, Any* p6, Any* p7);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:
* **p6**:
* **p7**:

## Research
```json
{
 "rva": "0x044BF400",
 "calls": 1,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "LOW: fills eight script arrays from manager 0x149e24dc0 lists 0..6 and 12 (valid ids only); shared.cs reads them as blips (GET_BLIP_COORDS, player blip, Destination via _FIND_BLIP_LOCATION_AND_INDEX). Window PED_RIDING_VEHICLE<x<SCRIPT_TASK"
}
```
