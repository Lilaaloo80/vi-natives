---
ns: GRAPHICS
aliases: ["_RESET_RENDER_SETTING"]
confidence: rage.tools iter2-medium
---
## _RESET_RENDER_SETTINGS_FOR_VOLUME

```c
// 0xF87ECCFCBCE9C5B7
void _RESET_RENDER_SETTINGS_FOR_VOLUME(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11FB0",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Removes every entry keyed by the volume id from the three lists of 149aae570 (filled by _SET_VOLUMETRIC_POSTFX_PARAMS) and recomputes enable byte 148528165; scripts call it right before DELETE_VOLUME. ResetRadar..<NAME<ResetRoute.."
}
```
