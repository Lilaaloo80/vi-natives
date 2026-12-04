---
ns: PED
aliases: ["_IS_PED_USING_VEHICLE"]
confidence: rage.tools iter1-medium
---
## _IS_PED_USING_VEHICLE_RIDE_POINT

```c
// 0x98D2B14C164B654D
BOOL _IS_PED_USING_VEHICLE_RIDE_POINT(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF6570",
 "calls": 14,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04BF6570/0x02146410 (3/1): resolves ped + BOOL (not string, ruling out IS_PED_USING_SCENARIO); walks scenario/attach-parent chain to vehicle (+0x30==2) with platform model flag 0x144fc6490/64b0; compoundkoltworkvangarage.cs uses as fallback when not seated."
}
```
