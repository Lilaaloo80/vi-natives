---
ns: GRAPHICS
aliases: ["_SET_POSITIONED_LIGHT_MAX_PITCH"]
confidence: rage.tools estimate low
---
## _SET_RECT_LIGHT_HORIZONTAL_ANGLE_LEFT

```c
// 0x68AB1A770D784686
void _SET_RECT_LIGHT_HORIZONTAL_ANGLE_LEFT(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04508720",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: light record float +0x68 = radians*57.2958, dirty +0x81; read back by _GET_RECT_LIGHT_HORIZONTAL_ANGLE. Set with 0xBC6D (+0x6c) from one slider, pi/2 for light type 3. RectLight sorts before SetRelationship*; LEFT/RIGHT split is a guess."
}
```
