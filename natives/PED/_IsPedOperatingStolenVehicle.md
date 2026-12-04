---
ns: PED
aliases: ["_IS_PED_OPERATING_VEHICLE", "_IS_PED_DRIVER_OF_VEHICLE"]
confidence: rage.tools iter2-medium
---
## _IS_PED_OPERATING_STOLEN_VEHICLE

```c
// 0xEC62D94C3159124C
BOOL _IS_PED_OPERATING_STOLEN_VEHICLE(Ped p0, Vehicle p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF5D00",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Ped uses the vehicle, its comp 0x12 has flag 8 and passes the theft check of _GET_VEHICLE_PED_WOULD_STEAL for its driver, and the seat-0 occupant is the ped; carjacking and shops scripts bail when true. Sorts IS_PED_ON_VEHICLE<x<PART_OF"
}
```
