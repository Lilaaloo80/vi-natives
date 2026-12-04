---
ns: TXD
aliases: ["_HAS_UI_ASSET_LOADED"]
confidence: rage.tools iter2-medium
---
## _HAS_TEXTURE_DICT_LOADED

```c
// 0xCBEFB608075B7A5B
BOOL _HAS_TEXTURE_DICT_LOADED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BFB60",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Key -> registry 149e24be8 (lookup 1444f19a0 that DRAW_SPRITE(_ARX)_WITH_UV runs on its dictionary arg) -> streaming slot, returns loaded. Script passes the same dict it then hands to DRAW_SPRITE_ARX_WITH_UV. After HAS_STREAMED_TXD_LOADED."
}
```
