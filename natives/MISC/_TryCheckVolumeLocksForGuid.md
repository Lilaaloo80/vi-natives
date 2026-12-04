---
ns: MISC
aliases: ["_TRY_COLLECT_INSTANCE_CONTENT_ITEMS"]
confidence: rage.tools iter2-medium
---
## _TRY_CHECK_VOLUME_LOCKS_FOR_GUID

```c
// 0x264BF4E193553E32
BOOL _TRY_CHECK_VOLUME_LOCKS_FOR_GUID(Entity p0, int p1, BOOL p2, Any* p3);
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
 "rva": "0x04A96700",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Guid's content entry (0x14a922c10) + int16 index -> 14188ee20 on the volume-lock manager 0x14a922f78 (_TRY_ACQUIRE_VOLUME_LOCK's); with collect, writes an array of instance handles (pool 0x14a922ec8) for type-1 lock entries."
}
```
