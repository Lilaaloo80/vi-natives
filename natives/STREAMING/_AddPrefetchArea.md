---
ns: STREAMING
aliases: ["_ADD_PED_AVOIDANCE_SPHERE"]
confidence: rage.tools exe-ghidra-medium
---
## _ADD_PREFETCH_AREA

```c
// 0xEB4BDA9D2F48B992
void _ADD_PREFETCH_AREA(float x, float y, float radius);
```

## Parameters
* **x**:
* **y**:
* **radius**:

## Research
```json
{
 "rva": "0x03C04C40",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Writes centre (x,y), radius and radius^2 into the 5-slot ring at 147f00c90 through the function _ADD_PREFETCH_FRUSTUM_TIMED also uses; sorts before it. clubscuffle passes a position and 30.0."
}
```
