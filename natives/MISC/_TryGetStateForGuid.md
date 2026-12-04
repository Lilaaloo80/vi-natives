---
ns: MISC
aliases: ["_TRY_GET_GUID_RECORD_DATA"]
confidence: rage.tools estimate low
---
## _TRY_GET_STATE_FOR_GUID

```c
// 0x0D46664DF32F38CB
BOOL _TRY_GET_STATE_FOR_GUID(Entity p0, Any* p1, Any* p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04A969C0",
 "calls": 16,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: content map 0x14a922c10 record: id +0x64 (must be nonzero), bytes +0x68/+0x69; zeros if absent. story000 feeds id+flags to _SET_LOCATION_RESTRICTED/HOSTILE_UNTIL and 0xF93F with timer+20000. SpawnPointForGuid<x<TryStart."
}
```
