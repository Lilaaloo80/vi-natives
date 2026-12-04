---
ns: VEHICLE
aliases: ["_GET_LOGICAL_VEHICLE_STATE"]
confidence: rage.tools iter1-medium
---
## _GET_LIGHTS_STATE

```c
// 0x67AB7A0838693A63
BOOL _GET_LIGHTS_STATE(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A83F70",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A83F70 (impl 0x04ab14c0): lights/siren comp 0x1c maps lightHash via FUN_14006bee0 (<0x40) & tests bitset +0x20 (same bitset as _IS_VEHICLE_IN_SIREN_STATE & _SET_LIGHTS_TO_CONTROL_INPUT_STATE). Called before _SET_VEHICLE_ALL_LIGHTS_ON(veh,0) in shared.cs:813305."
}
```
