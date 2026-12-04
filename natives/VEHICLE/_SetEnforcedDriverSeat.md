---
ns: VEHICLE
aliases: ["_SET_DRIVER_SEAT_INDEX"]
confidence: rage.tools estimate low
---
## _SET_ENFORCED_DRIVER_SEAT

```c
// 0x1A527EDDB4568D2F
void _SET_ENFORCED_DRIVER_SEAT(Vehicle p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BF88D0",
 "calls": 41,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: for seat -1/0 on a non-wrecked vehicle, stores seat+1 at use-comp +0x40 and moves ped flag 0x2000 (notify 0x2d) from old to new seat occupant. Scripts pass -1 when the player rides but does not drive. Sorts SetEnable..SetEntity."
}
```
