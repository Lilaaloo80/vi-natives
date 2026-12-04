---
ns: VEHICLE
aliases: ["_SET_VEHICLE_TYRE_BREAKABLE"]
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_TYRE_BULLETPROOF

```c
// 0x066BB7701A1F08A3
void _SET_VEHICLE_TYRE_BULLETPROOF(Vehicle p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A94C10",
 "calls": 12,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Wheels component, wheel by index table as SET_VEHICLE_TYRE_BURST/FIXED, byte +0xbdc = bool. freewaychallenge sets wheels 0,1,4,5 to 1 with SET_VEHICLE_STRONG/CAN_DEFORM_WHEELS(0), 0 on cleanup. Window TURRET_SPEED < x < TYRE_BURST."
}
```
