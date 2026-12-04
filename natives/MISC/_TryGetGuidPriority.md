---
ns: MISC
aliases: ["_TRY_GET_GUID_CONTENT_INDEX"]
confidence: rage.tools estimate low
---
## _TRY_GET_GUID_PRIORITY

```c
// 0x2F6D5909FD4B7B21
BOOL _TRY_GET_GUID_PRIORITY(Entity p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A967D0",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: instance in map 0x14a922d08 whose content type is valid -> writes its int16 at record +0x20. story000 sorts guid lists by it (a-b comparator) and keeps the lowest; 264B takes it. Window forbids nouns after HANDLE."
}
```
