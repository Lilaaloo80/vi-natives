---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _FREEZE_VEHICLE_WITH_ENGINE_ON

```c
// 0xB9CC3597CC6ED20C
void _FREEZE_VEHICLE_WITH_ENGINE_ON(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A81A30",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 18 of +0x10 of the vehicle's +0x9c record; world events set 1 on a parked vehicle with SET_VEHICLE_KEEP_ENGINE_ON_WHEN_ABANDONED and visibility tracking, 0 at cleanup. Noun guessed."
}
```
