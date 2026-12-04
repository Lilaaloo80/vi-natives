---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_INFO_FOR_ITEM_ON_ENTITY

```c
// 0x55B7A478431ADA8F
void _GET_INFO_FOR_ITEM_ON_ENTITY(Entity p0, Any* p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03E85C80",
 "calls": 22,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: entity comp 1450da490 writes int +0x1030 (item key) and copies GUID +0x1038/+0x1040 out (default GUID first); callers test _ITEMDATABASE_IS_KEY_VALID, also on animals. Window GET_INDEXED_ITEM_IN_ITEMSET..GET_INTERIOR."
}
```
