---
ns: VEHICLE
aliases: ["_GET_VEHICLE_PED_IS_OWNER"]
confidence: rage.tools estimate low
---
## _GET_VEHICLE_PED_WOULD_STEAL

```c
// 0x1A7C08EC2F2AD549
BOOL _GET_VEHICLE_PED_WOULD_STEAL(Vehicle p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A86E70",
 "calls": 18,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: vehicle comp 0x12 with tag 0xE8D5B353: true when forced (0x1000) or the ped is not its owner (stealing helpers 1406033b0/140603420) and flag 0x2000 set; scripts then check alarm. Same check as _IS_PED_OPERATING_STOLEN_VEHICLE"
}
```
