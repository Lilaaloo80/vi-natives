---
ns: SCRIPT
aliases: ["_TRY_CHECK_INSTANCE_CONTENT_READY", "_TRY_CHECK_GUID_INSTANCE_READY"]
confidence: rage.tools iter2-medium
---
## _TRY_CHECK_SCRIPT_INSTANCE_READY

```c
// 0x14DE7FE35905C6C5
BOOL _TRY_CHECK_SCRIPT_INSTANCE_READY(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A96690",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Finds the guid's record in instance map 0x14a922d08 and returns 142b2d320(record,bool) > 4, the same threshold at which 0x0302 hands out a handle. Called right after _UPDATE_SCRIPT_INSTANCE_POSITION. READY inferred."
}
```
