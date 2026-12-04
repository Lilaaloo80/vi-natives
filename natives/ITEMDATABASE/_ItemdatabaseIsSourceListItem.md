---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_IS_PAIR_ALLOWED", "_ITEMDATABASE_IS_MATCHING_FILTER"]
confidence: rage.tools estimate low
---
## _ITEMDATABASE_IS_SOURCE_LIST_ITEM

```c
// 0xD790C2F4B1F419C5
BOOL _ITEMDATABASE_IS_SOURCE_LIST_ITEM(Hash p0, Hash p1, Hash p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x03E8E090",
 "calls": 19,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: true if (item, variant) is in the 0x8BFB source list and not in the 0xA5E7 remove list, or is in its add list (base+add-remove, as shared func_37AB3E builds); shops/motelmudclub gate items. Exe IsKeyValid<X<Localization; shares SOURCE noun"
}
```
