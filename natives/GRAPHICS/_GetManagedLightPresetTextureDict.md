---
ns: GRAPHICS
aliases: ["_GET_LIGHT_PRESET_MENU_ICON"]
confidence: rage.tools estimate low
---
## _GET_MANAGED_LIGHT_PRESET_TEXTURE_DICT

```c
// 0xFBA93D8672D24441
Hash _GET_MANAGED_LIGHT_PRESET_TEXTURE_DICT(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04500430",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: preset entry u32 +0; gamemodes passes it as the first half of a two-part texture reference with 0x7ED1 (+8) for the preset menu item and per light list row. Dict vs name split is a guess."
}
```
