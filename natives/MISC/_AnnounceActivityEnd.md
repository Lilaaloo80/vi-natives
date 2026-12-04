---
ns: MISC
aliases: ["_AMBIENT_FEATURE_DISABLE"]
confidence: rage.tools estimate low
---
## _ANNOUNCE_ACTIVITY_END

```c
// 0xA87140F904F2F433
void _ANNOUNCE_ACTIVITY_END(BOOL p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044BCB30",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: posts log message 0xBFA75777/0xE96B33EB (by bool) via the _LOG_* event builder; shared class calls it with its id (conveniencestore, pawnshop) on exit, then f_14=false. End half of 0x652B; window ADD_FLEE_TARGET_PED..BUSYSPINNER_OFF."
}
```
