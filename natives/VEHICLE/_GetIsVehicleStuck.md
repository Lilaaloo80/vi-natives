---
ns: VEHICLE
confidence: rage.tools iter2-stub
---
## _GET_IS_VEHICLE_STUCK

```c
// 0x0F6BB7512E461A16
BOOL _GET_IS_VEHICLE_STUCK(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83BA0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Stub: writes 0 to the result and reads no argument; one script calls it on a vehicle before IS_PED_IN_VEHICLE. Name from position only (after _GET_IS_VEHICLE_SCRIPT_CONTROLLED, before GET_IS_WAYPOINT_RECORDING_LOADED)."
}
```
