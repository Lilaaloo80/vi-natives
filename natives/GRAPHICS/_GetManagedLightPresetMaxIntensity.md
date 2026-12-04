---
ns: GRAPHICS
aliases: ["_GET_LIGHT_PRESET_MAX_INTENSITY"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_PRESET_MAX_INTENSITY

```c
// 0xF4B208C4B724634B
float _GET_MANAGED_LIGHT_PRESET_MAX_INTENSITY(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045003D0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Preset entry float +0x2B0; gamemodes uses it as the upper bound of the easing lerp that feeds _SET_LIGHT_INTENSITY. Sorts INTENSITY_CURVE < x < TEXTURE_DICT in the GetManagedLightPreset* run."
}
```
