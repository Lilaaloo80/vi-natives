---
ns: VEHICLE
aliases: ["SET_NEXT_DESIRED_MOVE_STATE", "_SET_OIL_LEVEL"]
confidence: rage.tools iter1-high
---
## _SET_NITROUS_LEVEL

```c
// 0xF8608BD96BB7A1E7
void _SET_NITROUS_LEVEL(Vehicle p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A907B0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04A907B0 (3/0): resolves Vehicle comp 0x12 (0x1450572a0, same as _HAS_NITROUS +0xa8 & _IS_NITROUS_ACTIVE +0xac), writes +0xa4 = level * capacity(+0xa8). Called with 1.0f before _SET_NITROUS_AI_ENABLED in freewaychallenge/dirtracerfinale; right after _NITROUS_AI_ENABLED."
}
```
