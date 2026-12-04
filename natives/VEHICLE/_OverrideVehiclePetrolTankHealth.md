---
ns: VEHICLE
aliases: ["_SET_OVERRIDE_VEHICLE_THRESHOLD", "_SET_OVERRIDE_VEHICLE_PETROL_TANK_HEALTH"]
confidence: rage.tools iter1-high
---
## _OVERRIDE_VEHICLE_PETROL_TANK_HEALTH

```c
// 0x3D3EFDBC5EF45AE0
void _OVERRIDE_VEHICLE_PETROL_TANK_HEALTH(Vehicle p0, float health);
```

## Parameters
* **p0**:
* **health**:

## Research
```json
{
 "rva": "0x04A8C410",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C410(impl 0x4aa5a70) resolves Vehicle->fire comp (SharedBy12_StopEntityFire) and writes float +0x244=health; scripts pass 10000.0f after SET_DISABLE_VEHICLE_PETROL_TANK_FIRES (distinct from SET_VEHICLE_PETROL_TANK_HEALTH at 0x04A94170). True O..P band."
}
```
