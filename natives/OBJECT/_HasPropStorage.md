---
ns: OBJECT
confidence: rage.tools iter1-medium
---
## _HAS_PROP_STORAGE

```c
// 0x99AA091336E23A77
BOOL _HAS_PROP_STORAGE(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13FB0",
 "calls": 24,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04C13FB0->0x144c1eb10 checks entity component slot 0x14abbf41b != 0 (shared with _GET_STORED_ENTITIES_OF_ENTITY & _IS_PROP_STORAGE_BUSY); 24 calls (addictrecoverycenter.cs:123 on tagged props/vehicles); NOT HAS_PICKUP_BEEN_COLLECTED; fits window."
}
```
