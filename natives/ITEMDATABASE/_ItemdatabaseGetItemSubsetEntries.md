---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_STORAGE_OFFSET"]
confidence: rage.tools iter2-medium
---
## _ITEMDATABASE_GET_ITEM_SUBSET_ENTRIES

```c
// 0xD6970931B37304B3
Any _ITEMDATABASE_GET_ITEM_SUBSET_ENTRIES(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DCC0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "Same DB root lookup as 0x5A40, then follows a script int array of child ids (143e9b820) and returns that node's entry list as a 2-cell array; entries twin of peer _ITEMDATABASE_GET_ITEM_SUBSETS (node children)."
}
```
