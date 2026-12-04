---
ns: GRAPHICS
aliases: ["_GET_MOVABLE_LIGHT_SELECTED"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_PRESET_COUNT

```c
// 0x93E605BB2CA1AE3F
int _GET_MANAGED_LIGHT_PRESET_COUNT();
```

## Return value

## Research
```json
{
 "rva": "0x045002C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns u16 light manager +0x18, count of preset array +0x10 that PRESET_ICON/TITLE/TEXTURE_DICT index; gamemodes reads it to build the preset list. Sorts POSITION < x < PRESET_ICON."
}
```
