---
ns: MISC
aliases: ["_DOES_RAY_INTERSECT_BOX"]
confidence: rage.tools exe-ghidra-medium
---
## _DOES_RAY_INTERSECT_SPHERE

```c
// 0x76517B4F83CD27C4
BOOL _DOES_RAY_INTERSECT_SPHERE(Vector3 origin, Vector3 direction, Vector3 center, float radius, Vector3* hitCoords, Vector3* hitNormal, float* distance);
```

## Parameters
* **origin**:
* **direction**:
* **center**:
* **radius**:
* **hitCoords**:
* **hitNormal**:
* **distance**:

## Return value

## Research
```json
{
 "rva": "0x03E83ED0",
 "calls": 7,
 "arg_cells": 10,
 "return_cells": 1,
 "evidence": "pure math: quadratic discriminant of origin-center with radius^2, writes hit point, normalised (hit-center) normal and distance t; scripts pass normalised direction, area/volume position and its radius (_0x53367505DC197C72, GET_VOLUME_SCALE)"
}
```
