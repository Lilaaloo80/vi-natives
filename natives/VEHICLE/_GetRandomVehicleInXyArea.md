---
ns: VEHICLE
aliases: ["GET_SUITABLE_VEHICLE_OF_MODEL", "_GET_RANDOM_VEHICLE_OF_MODEL_IN_SPHERE"]
confidence: rage.tools iter1-medium
---
## _GET_RANDOM_VEHICLE_IN_XY_AREA

```c
// 0x0655B748BDA840CC
Vehicle _GET_RANDOM_VEHICLE_IN_XY_AREA(float x, float y, float z, float radius, Any model);
```

## Parameters
* **x**:
* **y**:
* **z**:
* **radius**:
* **model**:

## Return value

## Research
```json
{
 "rva": "0x04A85AD0",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 2,
 "evidence": "0x04A85AD0 (impl 0x04aad180): builds 2D AABB (minX,minY,-10000)..(maxX,maxY,+10000) (0xc61c4000/0x461c4000), optional modelHash via FUN_1400bf810, queries 0x14173ee40 & picks random match via SharedBy5_GetRandomVehicleInSphere (flags 0x104, 5/2); sorts right after _IN_SPHERE."
}
```
