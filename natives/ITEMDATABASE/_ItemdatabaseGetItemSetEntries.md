---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_RESTRICTIONS"]
confidence: rage.tools iter2-medium
---
## _ITEMDATABASE_GET_ITEM_SET_ENTRIES

```c
// 0x5A40EA054C33F259
Any _ITEMDATABASE_GET_ITEM_SET_ENTRIES(Hash p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DA00",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 2,
 "evidence": "DB 14abb8e50: bsearch root by key; subset 0 -> root entries (+0x18/+0x20), else recursive child search for the id -> its entries; returns a 2-cell script array of 0x18-byte elements. Third arg unused (scripts pass 0)."
}
```
