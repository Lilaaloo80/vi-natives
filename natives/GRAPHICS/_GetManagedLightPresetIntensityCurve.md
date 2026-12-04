---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_SLOT_TYPE"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_PRESET_INTENSITY_CURVE

```c
// 0x97A19F4DC914609B
int _GET_MANAGED_LIGHT_PRESET_INTENSITY_CURVE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500370",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Preset entry int +0x2B8; gamemodes passes it as the curve type of _EVALUATE_EASING_CURVE_LERP(curve, slider/100, 0.001, max) whose result goes to _SET_LIGHT_INTENSITY. In the GetManagedLightPreset* run."
}
```
