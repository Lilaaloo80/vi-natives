---
ns: STATS
confidence: rage.tools iter2-medium
---
## _STAT_HUNTER_ITEM_SOLD

```c
// 0x64582A4F8B3D4155
void _STAT_HUNTER_ITEM_SOLD(Hash p0, Ped p1, int p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04463BA0",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Maps the item hash through the stats-tracker map +0x200 (14332b970), resolves the buyer's character id (+0x21c, default 0xD1164ED2) and posts the sale via 143334dc0; only huntercontact calls it with item hash, contact ped and int64 price."
}
```
