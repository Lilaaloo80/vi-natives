---
ns: STREAMING
aliases: ["_REMOVE_SCRIPTED_SAFE_SPHERE"]
confidence: rage.tools iter2-medium
---
## _REMOVE_PREFETCH_AREA

```c
// 0xEC8FD993D6AB21EF
void _REMOVE_PREFETCH_AREA(float p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C11590",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "(x, y, radius): removes the entry matching within 0.001 from the 5-slot ring 147f00c90 that _ADD_PREFETCH_AREA fills, compacting it; clubscuffle adds and removes the same point with 30.0. Fits official window; conflicts with inferred neighbour 0x6CEA."
}
```
