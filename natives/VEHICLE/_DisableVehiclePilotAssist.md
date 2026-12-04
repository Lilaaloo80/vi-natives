---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _DISABLE_VEHICLE_PILOT_ASSIST

```c
// 0xA27BA470752F9564
void _DISABLE_VEHICLE_PILOT_ASSIST(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A80990",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: bit 7 of +0x10 in the flight-control flags (bit 4 _SET_HELI_AVOIDANCE_ENABLED, bit 8 _ENABLE_VEHICLE_DIRECT_CONTROL), change event 7; drone script sets it just before direct control. Noun guessed; among _DISABLE_VEHICLE_* run."
}
```
