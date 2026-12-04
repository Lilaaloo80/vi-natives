---
ns: ENTITY
confidence: rage.tools iter2-medium
---
## _GET_STORED_ENTITIES_OF_ENTITY

```c
// 0x4CE7928F8528FBC5
Any _GET_STORED_ENTITIES_OF_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13CC0",
 "calls": 84,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Dynamic entity -> prop-storage component (global slot 0x14abbf41b, as _HAS_PROP_STORAGE) list +0xc0; returns a new script array of the entity at each item +0xf8. Gated by _IS_PROP_STORAGE_BUSY; sorts GetStoreItemInfo..GetSubscriptionStatus."
}
```
