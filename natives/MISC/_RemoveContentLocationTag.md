---
ns: MISC
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_CONTENT_LOCATION_TAG

```c
// 0x35AA1A4E49E43CEA
BOOL _REMOVE_CONTENT_LOCATION_TAG(Hash location, Hash tag);
```

## Parameters
* **location**:
* **tag**:

## Return value

## Research
```json
{
 "rva": "0x03CD5CF0",
 "calls": 30,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Looks up location record in 0x149e25070 (as _ADD_CONTENT_LOCATION_TAG does), swap-removes the tag from int list +0x2C/+0x30, notifies, returns whether removed; scripts pass location hash and tag hash."
}
```
