---
ns: VEHICLE
aliases: ["_IS_VEHICLE_USABLE_BY_SCRIPT"]
confidence: rage.tools iter2-medium
---
## _IS_VEHICLE_TREATED_AS_MISSION

```c
// 0x12AA8DACC19C47DC
BOOL _IS_VEHICLE_TREATED_AS_MISSION(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044C0D80",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "True when global 14a94fdb1 is set, or model info +0x414 bit30/+0x408 bit7, else pop type +0xfa is 7 or 8 (mission/replay). Story tests the player's and partner's vehicles. Sorts after _IS_VEHICLE_STUCK_ON_SHORE, before IS_WAYPOINT_ACTIVE."
}
```
