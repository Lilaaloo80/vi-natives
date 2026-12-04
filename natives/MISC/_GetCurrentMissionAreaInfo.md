---
ns: MISC
aliases: ["GET_COLLECTIBLE_ITEM_INFO"]
confidence: rage.tools estimate low
---
## _GET_CURRENT_MISSION_AREA_INFO

```c
// 0xA427E8865CE9C046
BOOL _GET_CURRENT_MISSION_AREA_INFO(int p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x044FEF00",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: script area by id (FUN_144f1f810), extension type 0x71, fills a 64-byte out struct (area vfunc data, ext +0x10..+0x20, key, sorted 0x50-stride sub-entry for key, ext +0x68 list); false if area/ext absent. Locked to GetCurrent[L-O] by neighbours."
}
```
