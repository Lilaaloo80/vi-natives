---
ns: MISC
aliases: ["_HAS_CONTENT_ITEM_FLAG", "_HAS_CONTENT_COLLECTION_ITEM_OF_TYPE"]
confidence: rage.tools iter2-medium
---
## _HAS_CONTENT_COLLECTION_ITEM_FLAG

```c
// 0x91F71D5FF7D9FD87
BOOL _HAS_CONTENT_COLLECTION_ITEM_FLAG(int p0, Entity p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03CD3770",
 "calls": 15,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Runtime record 0x1492dff90, 142b32f00 tests the (Guid, flag) pair 0xC9C0 adds; shared.cs maps flags 0x8E75A817|First, 0xC9640383|Second, 0x9D6D8FB4|third to medal 3/2/1. Breaks exec order vs inferred _HAS_CONTENT_LOADED."
}
```
