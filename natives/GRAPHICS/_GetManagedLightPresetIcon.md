---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_SLOT_ENTITY"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_PRESET_ICON

```c
// 0x7ED12AA35AEFA0C9
Any _GET_MANAGED_LIGHT_PRESET_ICON(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500310",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Preset entry +0x8 (8 bytes); gamemodes passes it with 0xFBA9 (+0) to a texture-reference builder for preset menu entry 39. After _GET_MANAGED_LIGHT_PRESET_COUNT, before INTENSITY_CURVE; ICON is the texture half, noun inferred."
}
```
