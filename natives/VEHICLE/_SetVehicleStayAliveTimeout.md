---
ns: VEHICLE
aliases: ["_SET_VEHICLE_STALLED"]
confidence: rage.tools iter2-medium
---
## _SET_VEHICLE_STAY_ALIVE_TIMEOUT

```c
// 0x422CD0CBFB0FA862
void _SET_VEHICLE_STAY_ALIVE_TIMEOUT(Vehicle p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A94840",
 "calls": 17,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "+0x9c record byte +0x10 |= 0x80 and +0x38 = {now, 600000 ms}; called on wrecked or abandoned world-event vehicles after SET_VEHICLE_UNDRIVEABLE and tyre bursts. Sorts STATIONARY_AI..STAYS_FROZEN."
}
```
