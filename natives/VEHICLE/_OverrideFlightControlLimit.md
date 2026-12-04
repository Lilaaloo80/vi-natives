---
ns: VEHICLE
aliases: ["_SET_FLIGHT_CONTROL_LIMIT"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_FLIGHT_CONTROL_LIMIT

```c
// 0x975A19DEEE7F7124
void _OVERRIDE_FLIGHT_CONTROL_LIMIT(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C240",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C240(impl 0x4aa5c10) resolves Vehicle->aircraft comp 0x14 (0x145057780, shared w/ SET_AIRCRAFT_PILOT_SKILL_NOISE_SCALAR & SET_PLANE_TURBULENCE_MULTIPLIER) and writes float +0x338=limit (30.0f in airportheistfinale.cs:37617 before 0xDC7C). True O..P band."
}
```
