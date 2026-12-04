---
ns: MISC
aliases: ["_GET_MISSION_AREA_INFO", "_GET_MISSION_COMPOUND_DATA"]
confidence: rage.tools iter1-medium
---
## _GET_METADATA_OF_COMPOUND

```c
// 0x05F23D92E3E4FE8D
BOOL _GET_METADATA_OF_COMPOUND(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0BA30",
 "calls": 285,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03C0BA30->0x03C2E640: looks up compoundHash via 0x142afa5a0 (shared with _GET_COMPOUND_NUM_COMPLETED_TASKS/_IS_TASK_OF_COMPOUND_COMPLETE), memcpy 0xA0 bytes to outData; 285 calls with compound hashes. Not GET_NAME_OF_ZONE; sorts in GET_MAX..GET_NUMBER."
}
```
