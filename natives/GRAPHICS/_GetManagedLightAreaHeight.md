---
ns: GRAPHICS
aliases: ["_GET_METER_FRACTION"]
confidence: rage.tools iter2-high
---
## _GET_MANAGED_LIGHT_AREA_HEIGHT

```c
// 0x0C1B0CE52D9F9DE1
float _GET_MANAGED_LIGHT_AREA_HEIGHT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500030",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Script light array 0x14a02d000+0x28 (stride 0x90) float +0x58, the field _SET_LIGHT_AREA_HEIGHT writes. Gamemodes shows it x100 only for light type 2 and multiplies intensity by it and +0x5C. Sorted with _GET_MANAGED_LIGHT_COLOUR siblings."
}
```
