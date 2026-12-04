---
ns: VEHICLE
aliases: ["_SET_VEHICLE_HORN_DISABLED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_HEADLIGHTS_DISABLED

```c
// 0x815106AA134B48C1
void _SET_VEHICLE_HEADLIGHTS_DISABLED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A937E0",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: lights comp byte +0x61 bit3 = bool; +0x61 is the flags byte the headlight state code reads. motelgetpainkillers sets 1 with deformation scale and radio off. HeadlightShadows < HeadlightsDisabled < InactiveDuringPlayback."
}
```
