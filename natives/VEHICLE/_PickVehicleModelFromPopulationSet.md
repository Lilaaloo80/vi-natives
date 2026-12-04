---
ns: VEHICLE
aliases: ["_GET_VEHICLE_MODEL_FROM_SET", "_SET_POPULATION_MODEL_FROM_ASSET"]
confidence: rage.tools iter1-medium
---
## _PICK_VEHICLE_MODEL_FROM_POPULATION_SET

```c
// 0x132937CB80C520A3
void _PICK_VEHICLE_MODEL_FROM_POPULATION_SET(Hash p0, Hash* p1, int* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04A8C4F0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C4F0(impl 0x213b970) sets *outModel=-1,*outVar=-1, looks up type-2 (vehicle) set in 0x14a9ec8e0 (same type-2 as _CREATE_VEHICLE_ASYNC) and picks model+variation via 0x1414ddc10; callers pass _GET_COP_POPULATION_SET_FOR_JURISDICTION. True O..P band (Ped..Play)."
}
```
