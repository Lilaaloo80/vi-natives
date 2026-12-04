---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_SCRIPTED_VEHICLE_BEHAVIOUR_FLAG

```c
// 0x587DBD5A922CB14D
void _SET_SCRIPTED_VEHICLE_BEHAVIOUR_FLAG(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91270",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: adds vehicle component 0x30022 when enabling (same component SET_VEHICLE_OUT_OF_CONTROL uses for bit 14), sets its +0x10 bit 9 with notify 9; freewaychallenge sets 1 with SET_DISABLE_SUPERDUMMY. Sorts before _SET_SCRIPTED_VEHICLE_DRIVER_FLAG."
}
```
