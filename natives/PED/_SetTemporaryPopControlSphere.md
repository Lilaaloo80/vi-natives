---
ns: PED
aliases: ["SET_POP_CONTROL_SPHERE_THIS_FRAME", "_SET_POP_CONTROL_SPHERE"]
confidence: rage.tools iter1-medium
---
## _SET_TEMPORARY_POP_CONTROL_SPHERE

```c
// 0xC8DA141170B917D8
void _SET_TEMPORARY_POP_CONTROL_SPHERE(Vector3 p0, float p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BDBB90",
 "calls": 63,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "0x04BDBB90->0x04BDF280->0x03B6C6A0 sets script-priority-4 pop control sphere (coords, minRadius; maxRadius unused), cleared by CLEAR_POP_CONTROL_SPHERE (27x); called once on setup (activityhub.cs), not per-frame; renamed to fit SetTarget..SetTotal window."
}
```
