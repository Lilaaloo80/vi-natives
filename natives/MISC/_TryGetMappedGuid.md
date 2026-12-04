---
ns: MISC
confidence: rage.tools iter2-medium
---
## _TRY_GET_MAPPED_GUID

```c
// 0x1709ABE3666B28F6
BOOL _TRY_GET_MAPPED_GUID(Hash p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD9810",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(hash,&Guid) -> bool: binary-searches the 20-byte entries of 0x1492dfb80+0xc0 (count +0xc8) and copies the 16 bytes after the key; scripts pass Guid.Empty when flag 0x08000000 is set. Between _TRY_APPLY_LOCATION_STATES and _TRY_GET_SCRIPT_COMPONENT_OF_TYPE."
}
```
