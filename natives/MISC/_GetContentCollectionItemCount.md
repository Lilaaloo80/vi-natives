---
ns: MISC
aliases: ["_GET_COMPLETABLE_ITEM_COUNT"]
confidence: rage.tools iter2-medium
---
## _GET_CONTENT_COLLECTION_ITEM_COUNT

```c
// 0xA0A8E2F9BB2F0509
int _GET_CONTENT_COLLECTION_ITEM_COUNT(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD10D0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Definition map 0x1492dff80: returns the size (+0x1c) of the collection's Guid item map (cap +0x18, ptr +0x20). activityhub: progress = sum EAEE(id,flag) / sum this. Window ok; would need inferred _GET_CONTENT_AREA_ENTITY to sort after it."
}
```
