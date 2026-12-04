---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _SET_IS_SCRIPT_CONTROLLED_VEHICLE

```c
// 0x9C072E35609D58C4
void _SET_IS_SCRIPT_CONTROLLED_VEHICLE(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A900D0",
 "calls": 101,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: vehicle behaviour flag 41 (AI comp 144e24670 +0x14 bit9, notify 0x29), next to _SET_LAW_IGNORE_VEHICLE's flag 42 and co-used 17x with it after waypoint tasks. Noun guessed; window SetInteriorDirtLevel..SetLaneIndex."
}
```
