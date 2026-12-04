---
ns: VEHICLE
aliases: ["_SET_FLIGHT_CONTROL_SCALE"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_FLIGHT_CONTROL_SCALE

```c
// 0xDC7C7DA891F2910A
void _OVERRIDE_FLIGHT_CONTROL_SCALE(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C2A0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C2A0(impl 0x4aa5bb0) resolves Vehicle->aircraft comp 0x14 (0x145057780, same as 0x975A) and writes float +0x340=scale (0.9f in airportheistfinale.cs:37618 right after 0x975A(veh,30.0f)). True O..P band between MODIFY_VEHICLE_TOP_SPEED and RAISE_CONVERTIBLE_ROOF."
}
```
