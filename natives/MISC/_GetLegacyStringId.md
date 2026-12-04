---
ns: MISC
aliases: ["GET_LOG_CHANNEL_ENABLED"]
confidence: rage.tools estimate low
---
## _GET_LEGACY_STRING_ID

```c
// 0x1738B5FC246D29A8
int _GET_LEGACY_STRING_ID(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E86640",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: hashes the string with the 32-bit typed-hash function, namespace slot 0x1e (table 1499fed18; slots 0x14/0x17/0x18 are script method/event/enum names). native.cs wraps it as a typed-hash constructor. Slot noun unknown; kept beside _GET_LEGACY_STRING_HASH."
}
```
