---
ns: GRAPHICS
aliases: ["_GET_LIGHT_PRESET_NAME"]
confidence: rage.tools iter2-medium
---
## _GET_MANAGED_LIGHT_PRESET_TITLE

```c
// 0x8869149D210074DD
Hash _GET_MANAGED_LIGHT_PRESET_TITLE(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045004A0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Preset entry u32 +4; gamemodes builds HUD._CREATE_LOCALIZED_TEXT from it when non-zero, so a text label hash for the preset name. Sorts TEXTURE_DICT < x < _GET_MANAGED_LIGHT_STATIC_SHADOWS."
}
```
