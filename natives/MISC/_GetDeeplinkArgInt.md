---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_DEEPLINK_ARG_INT

```c
// 0x382121B2748F00E4
BOOL _GET_DEEPLINK_ARG_INT(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD1460",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "2/1: same deeplink argument map; 14221f4c0 strtol (base 10, 0x prefix base 16), requires full consumption, writes *out; returns success. shared.cs tries it right after _HAS_PENDING_DEEPLINK_FLAG."
}
```
