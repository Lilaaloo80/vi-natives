---
ns: VEHICLE
aliases: ["_SET_HEADLIGHT_STATE"]
confidence: rage.tools iter2-medium
---
## _SET_HEADLIGHT_STATE_OF_VEHICLE

```c
// 0x4F5D183C846CFE99
void _SET_HEADLIGHT_STATE_OF_VEHICLE(Vehicle p0, int p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04A8FB40",
 "calls": 37,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "(veh, state<4, mode<=2, time) -> lights comp 144ec4230(comp,4,...) writes byte +0x60 bits 0..2, the field _GET_HEADLIGHT_STATE_OF_VEHICLE reads; scripts pass (veh,2,0,0) beside SET_VEHICLE_LIGHTS. Sorts _SET_GLOBAL_* < x < _SET_HELI_*."
}
```
