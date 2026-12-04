---
ns: MISC
aliases: ["_SET_UNAVAILABLE_FLAG_OF_CONTENT_LOCATION", "_SET_POI_SUPPRESSED"]
confidence: rage.tools iter1-medium
---
## _SET_UNAVAILABLE_CONTENT_LOCATION

```c
// 0x4FE6BB85FEA33ED6
void _SET_UNAVAILABLE_CONTENT_LOCATION(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8AA0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CD8AA0->0x143cdc770 looks up locationHash in content-location table 0x149e25070, toggles bit 1 of +0x10 and notifies listeners; gamemodes.cs:50604 sets 0 when unlocked and 1 when locked (opposite of bit-0 discovered). Matches _SET_{ACTIVE,HIDDEN,INACTIVE}_CONTENT_LOCATION."
}
```
