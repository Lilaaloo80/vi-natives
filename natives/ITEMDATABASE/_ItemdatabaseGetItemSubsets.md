---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SUBSET_LIST"]
confidence: rage.tools iter1-medium
---
## _ITEMDATABASE_GET_ITEM_SUBSETS

```c
// 0xFFE079C8E451C6C2
Any _ITEMDATABASE_GET_ITEM_SUBSETS(Hash p0, Any p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DD30",
 "calls": 35,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03E8DD30->0x03E9B500 bsearches DB 0x14abb8e50+0x10 by rootKey, walks optional child path via 0x03E9B730, returns script array 0x759E9250 of node children (0x11B each). shared.cs:105312/709698 size array by Length. Window ITEMDATABASE_FILLOUT_ITEM_INFO..IS_BUYABLE_AWARD_VALID."
}
```
