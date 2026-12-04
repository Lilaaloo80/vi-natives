---
ns: GRAPHICS
aliases: ["_SET_POSITIONED_LIGHT_MAX_YAW"]
confidence: rage.tools estimate low
---
## _SET_RECT_LIGHT_HORIZONTAL_ANGLE_RIGHT

```c
// 0xBC6DD5B70B37AD93
void _SET_RECT_LIGHT_HORIZONTAL_ANGLE_RIGHT(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508770",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: light record float +0x6c = radians*57.2958, dirty +0x81; always set with 0x68AB (+0x68) to the same value (pi/2 for light type 3). Second component of the rect light horizontal angle; side name is a guess."
}
```
