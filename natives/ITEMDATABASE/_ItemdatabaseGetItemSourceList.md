---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_SLOT_DATA"]
confidence: rage.tools estimate low
---
## _ITEMDATABASE_GET_ITEM_SOURCE_LIST

```c
// 0x8BFBFDE2CEE11699
BOOL _ITEMDATABASE_GET_ITEM_SOURCE_LIST(Hash p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8DC00",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: DB 14abb8e50 table +0x20 (0x18-byte records) bsearch by key; fills {key, array of 8-byte (item, variant)}. shared builds base list minus 0xA5E7 remove list plus its add list; 0xD790 tests the same. Keys 0x15812A9B/0x782D43DB; noun guessed"
}
```
