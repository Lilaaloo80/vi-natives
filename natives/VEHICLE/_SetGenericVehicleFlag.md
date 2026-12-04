---
ns: VEHICLE
aliases: ["_SET_GANG_VEHICLE"]
confidence: rage.tools estimate low
---
## _SET_GENERIC_VEHICLE_FLAG

```c
// 0xB45E11C68DBF9030
void _SET_GENERIC_VEHICLE_FLAG(Vehicle p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8F9F0",
 "calls": 102,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: petrol-tank comp (slot 0x12, same as _SET_MIN_PETROL_LEVEL_FRACTION) byte +0xA0 = bool; mission setup passes 0 beside _SET_PETROL_LEVEL_FRACTION. Fuel noun cannot sort: label run forces SetGenericPartRatio < X < SetGlobalEntityLimit."
}
```
