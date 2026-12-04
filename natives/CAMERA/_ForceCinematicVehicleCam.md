---
ns: CAMERA
aliases: ["_FORCE_FIRST_PERSON_CAM_IN_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _FORCE_CINEMATIC_VEHICLE_CAM

```c
// 0x3D071693B6654C41
void _FORCE_CINEMATIC_VEHICLE_CAM(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD08F0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03CD08F0->143ce3340 sets +0x3f7 bit5=toggle on camCinematicDirector 0x1498c1478 (same byte as sibling 0xD505 bit0). All 9 calls pair with 0xD505 and guard on !IS_PED_ON_FOOT or vehicle state; sits between 0xD505 and _FORCE_GAMEPLAY_CAM_HEADING_LIMITS."
}
```
