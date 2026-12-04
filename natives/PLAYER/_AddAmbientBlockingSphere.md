---
ns: PLAYER
aliases: ["_ADD_AMBIENT_DISABLE_SPHERE"]
confidence: rage.tools iter2-medium
---
## _ADD_AMBIENT_BLOCKING_SPHERE

```c
// 0xB3396977EDBC959E
void _ADD_AMBIENT_BLOCKING_SPHERE(Vector3 p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FBC10",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Appends (coords,radius) to the 0x20-byte sphere ring 0x149e439b0 (count 0x149e439a4, lock 0x149e43168) and runs FUN_142d088b0(c,r,0); twins _REMOVE_ALL_AMBIENT_BLOCKING_SPHERES/_NEAR_COORD use the same ring with flag 1. Scripts pass ped coords, 20.0"
}
```
