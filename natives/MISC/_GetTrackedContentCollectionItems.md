---
ns: MISC
aliases: ["_GET_VARIANT_GUID_LIST", "_GET_TRACKED_ACTIVITY_GUIDS"]
confidence: rage.tools estimate low
---
## _GET_TRACKED_CONTENT_COLLECTION_ITEMS

```c
// 0x8F268E053AB28017
Any _GET_TRACKED_CONTENT_COLLECTION_ITEMS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3600",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: finds the runtime collection record (map 0x1492dff90, made by _START_TRACKING_CONTENT_COLLECTION), refreshes +0x18, returns span {ptr,count,0x10} of Guids at +0x40; read after _SIGNAL_CONTENT_COLLECTION_ITEM. ACTIVITY_GUIDS noun had no siblings left."
}
```
