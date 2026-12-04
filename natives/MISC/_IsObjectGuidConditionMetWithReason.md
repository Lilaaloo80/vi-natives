---
ns: MISC
aliases: ["_IS_PAUSE_CONDITION_MET_FOR_SCRIPT", "_IS_OBJECT_GUID_CONDITION_BLOCKED"]
confidence: rage.tools iter2-medium
---
## _IS_OBJECT_GUID_CONDITION_MET_WITH_REASON

```c
// 0xEADD6B39D749F8B8
BOOL _IS_OBJECT_GUID_CONDITION_MET_WITH_REASON(Entity p0, int p1, Any* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04A89190",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "GUID map 14a922c08 record +0x18: builds kind-N conditions and evaluates them, writing a reason code. worldevents keeps running (400) when true, else branches on reason 6/7 and terminates. Twin of 0xE540 (no reason); sorts first."
}
```
