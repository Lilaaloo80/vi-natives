---
ns: INVENTORY
aliases: ["_RESET_INVENTORY"]
confidence: rage.tools estimate low
---
## _RESET_LONGARM_CARRY_LIMIT

```c
// 0xE099B0504524EC04
BOOL _RESET_LONGARM_CARRY_LIMIT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8D840",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: (inventoryId)->found: same record and limiter 141AAC8D0 as 0x8534 but passes the stored default rec+0x3CC, so it restores the limit 0x8534 sets; twin noun shared; window REQUEST_WAYPOINT_RECORDING..RESET_VEHICLE_STUCK_TIMER; longarm = weapon class 3 guess"
}
```
