---
ns: VEHICLE
aliases: ["IS_VEHICLE_WEAPON_DISABLED", "_IS_VEHICLE_TRAPPED"]
confidence: rage.tools estimate low
---
## _IS_VEHICLE_TIPPED_OVER

```c
// 0x8153E3B13D5ED0D2
BOOL _IS_VEHICLE_TIPPED_OVER(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A8AA90",
 "calls": 15,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: comp 144db7a10 byte +0x224 bit2, ungated; _IS_VEHICLE_ROLLED_OVER (0xE8C4) reads the same bit behind a gate, so noun follows it. Scripts abort beside IS_VEHICLE_DRIVEABLE / waypoint playback. StuckTimerUp < Ti < TyreBurst."
}
```
