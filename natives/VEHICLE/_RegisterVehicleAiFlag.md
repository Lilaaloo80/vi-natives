---
ns: VEHICLE
aliases: ["_REGISTER_VEHICLE_IN_LOCK_VOLUME"]
confidence: rage.tools estimate low
---
## _REGISTER_VEHICLE_AI_FLAG

```c
// 0x399E0CA5841E1407
void _REGISTER_VEHICLE_AI_FLAG(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8CAF0",
 "calls": 23,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 16 of +0x10 of the vehicle's +0x9c record; set 1/0 beside _TRACK_VEHICLE_POSITION on the player's vehicle and on mission vehicles after volume locks. Meaning unresolved; window REFRESH..STUCK_TIMEOUT."
}
```
