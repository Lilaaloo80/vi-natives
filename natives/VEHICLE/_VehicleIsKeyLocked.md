---
ns: VEHICLE
confidence: rage.tools estimate low
---
## _VEHICLE_IS_KEY_LOCKED

```c
// 0x4ED3FB8C7EAA94AF
BOOL _VEHICLE_IS_KEY_LOCKED(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A96D60",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true when comp 0x12 flags bit 12 or 13 set (the 0xEF71/0xE0EF bits); story000 refuses entry with reason 0x217F22E3 or 18 when true. Noun follows _SET_VEHICLE_NEEDS_KEYS. Window USE_WAYPOINT..VEHICLE_IS_TOW_TRUCK."
}
```
