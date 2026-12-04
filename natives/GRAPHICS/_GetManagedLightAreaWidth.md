---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_BRIGHTNESS_SCALE"]
confidence: rage.tools iter2-high
---
## _GET_MANAGED_LIGHT_AREA_WIDTH

```c
// 0xB2CAE6886EA68034
float _GET_MANAGED_LIGHT_AREA_WIDTH(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500090",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Script light array 0x14a02d000+0x28 (stride 0x90) float +0x5C, the field _SET_LIGHT_AREA_WIDTH writes; twin of 0x0C1B (+0x58). Shown x100 for light type 2 and multiplied into intensity. Before _GET_MANAGED_LIGHT_COLOUR."
}
```
