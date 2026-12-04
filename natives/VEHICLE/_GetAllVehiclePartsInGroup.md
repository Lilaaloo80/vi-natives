---
ns: VEHICLE
aliases: ["_GET_VEHICLE_PART_GROUP_PARTS"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_ALL_VEHICLE_PARTS_IN_GROUP

```c
// 0x6E0B2C1768B0DA7B
BOOL _GET_ALL_VEHICLE_PARTS_IN_GROUP(Vehicle p0, Hash groupHash, Any* outParts);
```

## Parameters
* **p0**:
* **groupHash**:
* **outParts**:

## Return value

## Research
```json
{
 "rva": "0x02B78C70",
 "calls": 19,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "fills a script array with the part hashes whose group matches (damage component or model part list); scripts foreach the result into _SET_VEHICLE_PART_PARAMETER"
}
```
