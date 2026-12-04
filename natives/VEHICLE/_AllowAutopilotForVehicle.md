---
ns: VEHICLE
aliases: ["ALLOW_BOAT_BOOM_TO_ANIMATE", "_ALLOW_BOAT_BOOM_TO_ANIMATE"]
confidence: rage.tools iter1-medium
---
## _ALLOW_AUTOPILOT_FOR_VEHICLE

```c
// 0x07E9C92EEC14D8A4
void _ALLOW_AUTOPILOT_FOR_VEHICLE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7E830",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A7E830 (impl 0x04abda50): vehicle AI/task comp 0x2c (FUN_144fe39f0, 51 AI/drive natives) sets +0x60 bit 0=!toggle. Not ALLOW_BOAT_BOOM_TO_ANIMATE: called on cars w/ tyres (clubvideo), temp actions (missingtouristsconclusion), paired w/ player autopilot overrides."
}
```
