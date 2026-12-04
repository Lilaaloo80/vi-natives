---
ns: VEHICLE
aliases: ["_SET_CLEAR_VEHICLE_DAMAGE_STATE", "_SET_CLEAR_FREEZE_WAITING_ON_COLLISION_ONCE_PLAYER_ENTERS"]
confidence: rage.tools iter1-medium
---
## _SET_CLEAR_VEHICLE_DAMAGE

```c
// 0x46E0930180CA6E6F
void _SET_CLEAR_VEHICLE_DAMAGE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8EAB0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8EAB0 (3/0): ignores bool arg and calls 0x04a9d780 (exact SET_VEHICLE_FIXED impl) resetting damage/deformation/physics comps; NOT freeze/collision. Called with 0 beside SET_VEHICLE_STRONG/LOWER_CONVERTIBLE_ROOF in billionairefinale/motel; fits SET_CAN..SET_CURRENT."
}
```
