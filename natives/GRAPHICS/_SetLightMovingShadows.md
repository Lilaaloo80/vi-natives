---
ns: GRAPHICS
aliases: ["_SET_LIGHT_INTERIOR_ONLY"]
confidence: rage.tools iter2-medium
---
## _SET_LIGHT_MOVING_SHADOWS

```c
// 0x8472E3D7B337BF50
void _SET_LIGHT_MOVING_SHADOWS(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506A30",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "2/0; light record byte +0x41, dirty +0x81, the field _GET_MANAGED_LIGHT_MOVING_SHADOWS reads; gamemodes sets it with _SET_LIGHT_SHADOWS_ENABLED (+0x42) as a shadow mode. Sorts _SET_LIGHT_INTENSITY < x < _SET_LIGHT_POSITION."
}
```
