---
ns: PLAYER
confidence: rage.tools estimate low
---
## _GET_PROSPECTIVE_ENTRY_VEHICLE

```c
// 0x3F087225A764EE54
Entity _GET_PROSPECTIVE_ENTRY_VEHICLE(BOOL p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCE3E0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 2,
 "evidence": "LOW: local player -> vehicle via the ride-point/attach-parent walk of _IS_PED_USING_VEHICLE_RIDE_POINT, optional LOS probe; story000 calls (1,1) while riding, feeds GET_DRIVER_OF_VEHICLE. Noun forced by _GET_PROMPT_TARGET_ENTITY < x < GET_RELATIONSHIP."
}
```
