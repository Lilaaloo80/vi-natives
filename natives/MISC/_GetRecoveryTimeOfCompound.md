---
ns: MISC
aliases: ["_GET_RECOVERY_TIME_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_RECOVERY_TIME_OF_COMPOUND

```c
// 0x5CF9E36084F43F80
int _GET_RECOVERY_TIME_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0C1B0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: compound record int +0x18 (getter twin of 0x83CD), a seconds-since-base-year time compared with _GET_SECONDS_SINCE_BASE_YEAR; skipped when state flag 10 set. Window GET_PROGRESS_DATA_OF_COMPOUND..GET_RENDER_ROUTE."
}
```
