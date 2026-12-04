---
ns: VEHICLE
aliases: ["_GET_VEHICLE_PART_DAMAGE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_VEHICLE_PART_RAW_DAMAGE

```c
// 0x3AF90116C7183177
float _GET_VEHICLE_PART_RAW_DAMAGE(Vehicle p0, int partHash);
```

## Parameters
* **p0**:
* **partHash**:

## Return value

## Research
```json
{
 "rva": "0x02B78F20",
 "calls": 31,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "finds the part by hash in the damage component (+0x14c/+0x150) and returns its float +0x10; scripts compare it with _GET_VEHICLE_PART_MAX_DAMAGE (ratio) and >1000 for engine"
}
```
