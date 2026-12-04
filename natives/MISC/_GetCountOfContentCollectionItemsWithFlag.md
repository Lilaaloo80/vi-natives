---
ns: MISC
aliases: ["_GET_COUNT_OF_COMPLETABLE_ITEMS_IN_STATE"]
confidence: rage.tools iter2-medium
---
## _GET_COUNT_OF_CONTENT_COLLECTION_ITEMS_WITH_FLAG

```c
// 0xEAEE5B3A3646ABBF
int _GET_COUNT_OF_CONTENT_COLLECTION_ITEMS_WITH_FLAG(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD11F0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Runtime record in map 0x1492dff90: flag 0 returns the pair map size (+0x1c), else counts (item, flag) pairs with that flag (pairs added by 0xC9C0). activityhub sums it with flags 0x8E75A817/0xC9640383 against 0xA0A8 totals."
}
```
