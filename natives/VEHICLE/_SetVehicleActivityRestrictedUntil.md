---
ns: VEHICLE
aliases: ["_SET_VEHICLE_ACTIVE_UNTIL_TIME"]
confidence: rage.tools estimate low
---
## _SET_VEHICLE_ACTIVITY_RESTRICTED_UNTIL

```c
// 0xF93F240A8AF21800
void _SET_VEHICLE_ACTIVITY_RESTRICTED_UNTIL(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91970",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: kind-0 entry (no subtype) of the 147bd6130 timer map, third of the 2FD5/664F/F93F trio checked by 0x4CA9. Span-1 window SetVehicleActiveForPedNavigation..SetVehicleAi forces SET_VEHICLE_AC.. ; ACTIVITY guessed."
}
```
