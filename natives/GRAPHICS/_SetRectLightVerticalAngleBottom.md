---
ns: GRAPHICS
aliases: ["_SET_POSITIONED_LIGHT_MIN_PITCH"]
confidence: rage.tools estimate low
---
## _SET_RECT_LIGHT_VERTICAL_ANGLE_BOTTOM

```c
// 0x83F2E001054E1B01
void _SET_RECT_LIGHT_VERTICAL_ANGLE_BOTTOM(int p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x045087C0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: light record float +0x70 = radians*57.2958, dirty +0x81; read back by _GET_RECT_LIGHT_VERTICAL_ANGLE. Set with 0xDCB6 (+0x74) from one slider, 0 for light type 3. BOTTOM/TOP split is a guess."
}
```
