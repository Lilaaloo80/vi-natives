---
ns: VEHICLE
aliases: ["GET_VEHICLE_NUM_OF_BROKEN_LOOSEN_PARTS", "_WHEELS_GET_VEHICLE_TRACTION", "_GET_VEHICLE_WHEEL_CONDITION"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_WHEEL_TRACTION

```c
// 0x44D7211106D733B8
float _GET_VEHICLE_WHEEL_TRACTION(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A97BB0",
 "calls": 14,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 0..1 score over wheels comp list: wheel load, slip (|v|*0.25-0.75), contact flags, burst state, smoothed; scripts treat <= 0.01 as disabled and need >= 0.6 beside deformation and engine health"
}
```
