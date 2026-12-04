---
ns: VEHICLE
aliases: ["_DISABLE_VEHICLE_DRIVER_MODE", "_DISABLE_VEHICLE_BEHAVIOUR"]
confidence: rage.tools iter1-medium
---
## _DISABLE_VEHICLE_BEHAVIOUR_FLAG

```c
// 0xDCDA5E7A5BF07361
void _DISABLE_VEHICLE_BEHAVIOUR_FLAG(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044BDAC0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x044BDAC0->0x044f70a0: ResolveVehicleRef, driver AI comp 144e24670+0x130 slot 23, clears bit in +0x40 (1456b18c0) and disables bit 23/calls vf+0x20 when empty; robbergetawaydriver passes 0 on cars. Not DISABLE_INDIVIDUAL_PLANE_PROPELLER."
}
```
