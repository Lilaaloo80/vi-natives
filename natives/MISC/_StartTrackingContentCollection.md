---
ns: MISC
aliases: ["_START_TRACKING_ACTIVITY"]
confidence: rage.tools iter2-medium
---
## _START_TRACKING_CONTENT_COLLECTION

```c
// 0x0F64267B5E4B98B2
void _START_TRACKING_CONTENT_COLLECTION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD9190",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "142b33ed0: if the hash is a defined collection (0x1492dff80) and has no runtime record yet, creates its 0x50-byte record in 0x1492dff90; scripts call it when !_IS_CONTENT_COLLECTION_AVAILABLE, before BAF8/16BD. Sorts _START_NEW_STORY_MODE < x."
}
```
