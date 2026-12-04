---
ns: VEHICLE
aliases: ["_PROTECT_VEHICLE_FLAG", "_SET_VEHICLE_IS_PROTECTED"]
confidence: rage.tools iter1-medium
---
## _PROTECT_VEHICLE_PLATFORM_STATE

```c
// 0x3D56226E656A4724
void _PROTECT_VEHICLE_PLATFORM_STATE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C770",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C770(impl 0x4aa57a0) checks platform-vehicle model predicates (0x144fc6490/0x144fc64b0, shared w/ _IS_PLATFORM_VEHICLE), gets platform comp (0x1406ca280) and sets +0x298 bit 3=toggle; called w/ 1 beside SET_VEHICLE_STRONG in bankheistfinale & robberboatchase."
}
```
