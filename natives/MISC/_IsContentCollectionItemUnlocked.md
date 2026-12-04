---
ns: MISC
aliases: ["_IS_CONTENT_ITEM_VISIBLE", "_IS_CONTENT_COLLECTION_CONTAINING_ITEM"]
confidence: rage.tools estimate low
---
## _IS_CONTENT_COLLECTION_ITEM_UNLOCKED

```c
// 0x0D225FE03F489D7F
BOOL _IS_CONTENT_COLLECTION_ITEM_UNLOCKED(int p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD3F20",
 "calls": 30,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: finds the Guid in the collection definition (0x1492dff80) and evaluates its 0x30-byte conditions (142b33880) against the runtime flags; shared.cs status 0 when false. Sorts after _IS_CONTENT_COLLECTION_AVAILABLE. Verb guessed."
}
```
