---
ns: MISC
aliases: ["_ADD_CONTENT_ITEM_FLAG"]
confidence: rage.tools iter2-medium
---
## _ADD_CONTENT_COLLECTION_ITEM_FLAG

```c
// 0xC9C018F36DC45F85
void _ADD_CONTENT_COLLECTION_ITEM_FLAG(int p0, Entity p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CCD5B0",
 "calls": 5,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Finds collection hash in runtime map 0x1492dff90, converts the 2-cell Guid and inserts the (item, flag) pair into its pair map; twin of 0x91F7 HAS check. Scripts loop result hashes onto one item. Sorts _ADD_BUDDY_AREA < x < _ADD_CONTENT_LOCATION_TAG."
}
```
