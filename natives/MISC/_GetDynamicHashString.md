---
ns: MISC
aliases: ["GET_ENUM_VALUE_FROM_STRING"]
confidence: rage.tools estimate low
---
## _GET_DYNAMIC_HASH_STRING

```c
// 0x953E3D745EBD5F97
Any _GET_DYNAMIC_HASH_STRING(const char* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E85310",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: script string -> GET_HASH_KEY-family 64-bit hasher with namespace 6 (B328=0, B89B=1, 3B78=2, class name=10, field name=11). Only native.cs wrappers (non-empty else 0L). Noun is a placeholder; window GET_COORDS_OF_PROJECTILE..GET_FRAME_COUNT."
}
```
