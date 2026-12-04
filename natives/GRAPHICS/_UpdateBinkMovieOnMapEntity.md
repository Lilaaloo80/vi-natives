---
ns: GRAPHICS
aliases: ["_UPDATE_MAP_ENTITY_BINK_MOVIE"]
confidence: rage.tools exe-ghidra-medium
---
## _UPDATE_BINK_MOVIE_ON_MAP_ENTITY

```c
// 0xE309B60C1D5C5EFE
BOOL _UPDATE_BINK_MOVIE_ON_MAP_ENTITY(int mapEntity, int slot, int binkMovie);
```

## Parameters
* **mapEntity**:
* **slot**:
* **binkMovie**:

## Return value

## Research
```json
{
 "rva": "0x03C17ED0",
 "calls": 22,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Resolves a map entity handle (143c21b20, shared with map-entity render-target natives) then the same bink-handle slot writer as B385; scripts pass the handle from _SET_BINK_MOVIE_FROM_HASH before _ATTACH_BINK_MOVIE_TO_ENTITY_RENDER_TARGET."
}
```
