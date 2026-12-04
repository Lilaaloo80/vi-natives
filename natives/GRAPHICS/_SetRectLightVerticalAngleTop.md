---
ns: GRAPHICS
aliases: ["_SET_POSITIONED_LIGHT_MIN_YAW"]
confidence: rage.tools estimate low
---
## _SET_RECT_LIGHT_VERTICAL_ANGLE_TOP

```c
// 0xDCB62106D19F9F6E
void _SET_RECT_LIGHT_VERTICAL_ANGLE_TOP(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508810",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: light record float +0x74 = radians*57.2958, dirty +0x81; always set with 0x83F2 (+0x70) to the same value. Second component of the rect light vertical angle; last before the relationship setters."
}
```
