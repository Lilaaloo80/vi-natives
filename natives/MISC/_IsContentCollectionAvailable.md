---
ns: MISC
aliases: ["IS_CONTENT_ITEM_LOCKED"]
confidence: rage.tools iter1-medium
---
## _IS_CONTENT_COLLECTION_AVAILABLE

```c
// 0x42123B112A826BCC
BOOL _IS_CONTENT_COLLECTION_AVAILABLE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3EC0",
 "calls": 11,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03CD3EC0->143ce1390 probes SwissTable 0x1492dff90/98 (0x50B entries) for collectionHash and returns entry!=0xffffffff. 11 calls in gamemodes.cs/shared.cs gate _IS_CONTENT_COLLECTION_CONTAINING_ITEM (0x0D22); not IS_DLC_PRESENT. Sorts cleanly before 0x0D22 in window."
}
```
