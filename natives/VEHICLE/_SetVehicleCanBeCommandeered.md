---
ns: VEHICLE
aliases: ["_SET_VEHICLE_CAN_BE_STUCK_CHECKED"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_CAN_BE_COMMANDEERED

```c
// 0x59D3075D3CDA5945
void _SET_VEHICLE_CAN_BE_COMMANDEERED(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A92150",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle-use comp (SharedBy42, as fleeing-peds/door-lock natives) +0x10 bit26 = bool; introairboat toggles it with SET_VEHICLE_IS_CONSIDERED_BY_PLAYER and SET_VEHICLE_CAN_BE_USED_BY_FLEEING_PEDS. Sorts Burnout..CanBeTargetted."
}
```
