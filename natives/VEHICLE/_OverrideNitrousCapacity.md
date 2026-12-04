---
ns: VEHICLE
aliases: ["_SET_FUEL_CONSUMPTION_SCALE"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_NITROUS_CAPACITY

```c
// 0x20040CD6E8318D64
void _OVERRIDE_NITROUS_CAPACITY(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8C300",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A8C300(impl 0x4aa5b50) writes vehicle comp 0x12 (0x1450572a0) float +0xa8=capacity; _SET_NITROUS_LEVEL (0xF860) writes +0xa4=frac*(+0xa8) next line in freewaychallenge.cs:12583/16935 beside _SET_NITROUS_AI_ENABLED. True O..P band (MODIFY..RAISE); anchors C++ bumps."
}
```
