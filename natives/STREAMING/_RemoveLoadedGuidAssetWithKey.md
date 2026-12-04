---
ns: STREAMING
aliases: ["_REMOVE_ASSET_WITH_KEY", "_REMOVE_GUID_ENTITY_WITH_KEY"]
confidence: rage.tools iter2-medium
---
## _REMOVE_LOADED_GUID_ASSET_WITH_KEY

```c
// 0xA60E381EC1A27E66
void _REMOVE_LOADED_GUID_ASSET_WITH_KEY(Any* p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04460D70",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Release twin of 0x87B3: same Guid->id and key mix, then 142b38190 (also _REMOVE_LOADED_GUID_ASSET's release). shared.cs pairs it with 0x87B3; sits just before _REMOVE_LOADED_GUID_ASSET, as the load pair does."
}
```
