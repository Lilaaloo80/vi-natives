---
ns: MISC
aliases: ["_QUERY_DATA_ITEM_DISCOVERABLE_KEYS", "_QUERY_ITEMSET_FROM_ITEM"]
confidence: rage.tools estimate low
---
## _QUERY_DATA_ITEM_FIND

```c
// 0xB330F335BBABBCF7
Any _QUERY_DATA_ITEM_FIND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x045045D0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: same record lookup (1401a3430) as the _QUERY_DATA_ITEM_* family; returns a new script array holding the found record, or an empty one. Renamed from ITEMSETS to keep order before _QUERY_DATA_ITEM_GET_TAGS."
}
```
