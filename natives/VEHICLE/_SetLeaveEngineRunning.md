---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_LEAVE_ENGINE_RUNNING

```c
// 0xE80895E54AD301C5
void _SET_LEAVE_ENGINE_RUNNING(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A901F0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle behaviour flag 58 (AI comp +0x14 bit26, notify 0x3a); dealershiptheft sets 1 right before SET_VEHICLE_ENGINE_ON(veh,1,1,0). Window SetLawIgnoreVehicle < SetLe < SetLevelCrossingsDisabled; noun guessed."
}
```
