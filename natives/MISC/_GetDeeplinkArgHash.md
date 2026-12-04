---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_DEEPLINK_ARG_HASH

```c
// 0xFF0AA891B3A969D9
BOOL _GET_DEEPLINK_ARG_HASH(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD1400",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "2/1: same deeplink argument map; 144fc2180 joaat-hashes the argument text into *out; returns whether the key held a value. Third typed getter in the shared.cs chain (BOOL<GUID<HASH<INT)."
}
```
