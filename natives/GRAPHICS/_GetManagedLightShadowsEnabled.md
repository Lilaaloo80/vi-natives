---
ns: GRAPHICS
aliases: ["_GET_LIGHT_RELATIVE_TO_CAMERA", "_GET_MANAGED_LIGHT_STATIC_SHADOWS"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_SHADOWS_ENABLED

```c
// 0xA5D62948F380AB65
BOOL _GET_MANAGED_LIGHT_SHADOWS_ENABLED(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500510",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Light record byte +0x42, the field _SET_LIGHT_SHADOWS_ENABLED writes; gamemodes reads with +0x41 (moving shadows), both 0 = no shadows. Sorts PRESET_TITLE < x < TYPE."
}
```
