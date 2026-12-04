---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_GET_OR_ADD_ITEM

```c
// 0x146B1CD1E0D9C3C3
BOOL _TAG_GET_OR_ADD_ITEM(Hash tag, Hash scope, int flags);
```

## Parameters
* **tag**:
* **scope**:
* **flags**:

## Return value

## Research
```json
{
 "rva": "0x04466D50",
 "calls": 12,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(tag,scope,flags): 142a06570 calls generic worker 1429fa0f0 with record type 0xA22723E1 (the 0x6F91 item type), as _TAG_GET_OR_ADD_PROP/_VEHICLE do with theirs; returns success."
}
```
