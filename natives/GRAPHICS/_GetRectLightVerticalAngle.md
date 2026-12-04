---
ns: GRAPHICS
confidence: rage.tools estimate low
---
## _GET_RECT_LIGHT_VERTICAL_ANGLE

```c
// 0x4A845CCF34305926
float _GET_RECT_LIGHT_VERTICAL_ANGLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04501750",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: light record float +0x70 * deg-to-rad, companion of 0xEF7E (+0x68), shown for light type 3; set by 0x83F2. Sorts after HORIZONTAL and before _GET_RELATIONSHIP_STAT_INT; axis guessed."
}
```
