---
ns: MISC
aliases: ["_GET_ACTIVE_FLAG_OF_ITEM_GUID"]
confidence: rage.tools estimate low
---
## _GET_ACTIVE_GUID_TYPE

```c
// 0x5EDFE108B19BE3E9
int _GET_ACTIVE_GUID_TYPE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A81A90",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: keys the 2-cell guid (145258940) into content map 0x14a922c08/c10 and returns entry byte +0x20 (0 if absent); scripts pass _GET_SCRIPT_THREAD_GUID(this thread) and compare with 2/4/6. Locked to GetA[a-l] by neighbours."
}
```
