---
ns: INVENTORY
aliases: ["_INVENTORY_LOOKUP_BUNDLE_ITEM", "_INVENTORY_IS_ITEM_CHILD_ID_AT_INDEX"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_IS_ITEM_BUNDLE_ITEM_ID_AT_INDEX

```c
// 0x223487AAD381956F
int _INVENTORY_IS_ITEM_BUNDLE_ITEM_ID_AT_INDEX(int p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E8AA50",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Bundle-tagged (0xA9CC1A47) item: element index of child array (+0x170, count +0x16c) -> child item id, else invalid id; scripts loop 0.._IS_ITEM_BUNDLE_ITEM_COUNT and feed GET_ALL_ITEM_DATA_WITH_ITEMID. Twin noun of E041; sorts after its Count"
}
```
