---
ns: TASK
confidence: rage.tools estimate low
---
## _VEHICLE_WAYPOINT_PLAYBACK_USE_STRICT_ROUTE

```c
// 0xBCAEA8542F700DA7
void _VEHICLE_WAYPOINT_PLAYBACK_USE_STRICT_ROUTE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A97190",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: same waypoint-playback task as 0xB453, byte +0x4B0 bit0 = bool; called after _ADD_VEHICLE_CONTROL_INPUT_MODIFIER with its caller's bool. Meaning of bit0 unknown; sorts after 0xB453."
}
```
