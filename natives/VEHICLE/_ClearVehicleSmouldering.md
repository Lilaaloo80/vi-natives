---
ns: VEHICLE
aliases: ["_CLEAR_VEHICLE_STATE_COUNTER"]
confidence: rage.tools estimate low
---
## _CLEAR_VEHICLE_SMOULDERING

```c
// 0x4DE55F6043573D55
void _CLEAR_VEHICLE_SMOULDERING(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A7FDA0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: fire comp +0x244=0 (the _OVERRIDE_VEHICLE_PETROL_TANK_HEALTH field); with bool stops fire/smoke ptfx entries, clears +0x250 bit 0x40, resets damage state; used as else-branch of that override; sorts ROUTE_HISTORY..LANDING_GEAR"
}
```
