---
ns: VEHICLE
aliases: ["_GET_LOGICAL_VEHICLE_FLAG"]
confidence: rage.tools iter1-medium
---
## _GET_LIGHTS_FLAG

```c
// 0x4D649D5A69C1BD17
BOOL _GET_LIGHTS_FLAG(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A83F10",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x04A83F10 (impl 0x04ab1520): lights/siren comp 0x1c (shared w/ IS_VEHICLE_SIREN_ON, _SET_LIGHTS_STATE) maps lightHash via FUN_14006bee0 & tests bitset +0x28 (3/1). Not GET_LIVERY_NAME; gamemodes reads w/ 0x67AB7A08 (+0x20) & 0x79CE36F6; sorts before _GET_LIGHTS_STATE."
}
```
