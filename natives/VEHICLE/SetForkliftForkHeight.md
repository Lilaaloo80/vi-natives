---
ns: VEHICLE
aliases: ["_SET_GENERIC_PART_RATIO"]
confidence: rage.tools r2-official
---
## SET_FORKLIFT_FORK_HEIGHT

```c
// 0xA44FA5AF6C1D21B8
void SET_FORKLIFT_FORK_HEIGHT(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F990",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Renamed to GTA V name: forklift flag +0x413&0x20, drives both fork axes to a 0..1 ratio between limits, as GTA V's (0 low,1 high); 3 cells; name freed by 0xC4FF demotion; fits SetForcedFacingObject<x<SetGenericVehicleFlag."
}
```
