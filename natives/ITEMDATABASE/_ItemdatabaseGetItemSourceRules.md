---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_STAT_DATA"]
confidence: rage.tools estimate low
---
## _ITEMDATABASE_GET_ITEM_SOURCE_RULES

```c
// 0xA5E78ACDE0708B78
BOOL _ITEMDATABASE_GET_ITEM_SOURCE_RULES(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DC60",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: DB 14abb8e50 table +0x30 (0x28-byte records) bsearch; fills {key, add list, remove list} of (item, variant); scripts apply it to the 0x8BFB source list (shop key f_98). Sorts after SOURCE_LIST, before GET_ITEM_SUBSET_ENTRIES"
}
```
