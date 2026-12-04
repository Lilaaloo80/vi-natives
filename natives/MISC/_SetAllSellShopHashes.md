---
ns: MISC
aliases: ["SET_FOCUS_INTERIOR_ROOM", "_SET_AMBIENT_STORY_STATE"]
confidence: rage.tools estimate low
---
## _SET_ALL_SELL_SHOP_HASHES

```c
// 0x68679A54F36E038F
void _SET_ALL_SELL_SHOP_HASHES(Hash p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04462030",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: stores three ints in globals 0x14856bd98/9c/a0 only. story000 passes three shop hashes defaulting to Hash(\"sell_shop_default\"), each the best-ranked shop of a category. Window SET_ALL_MAPDATA_CULLED..SET_ASSET_GROUP_*."
}
```
