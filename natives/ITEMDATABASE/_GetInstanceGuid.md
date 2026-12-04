---
ns: ITEMDATABASE
aliases: ["_GET_INVENTORY_ITEM_GUID"]
confidence: rage.tools iter2-medium
---
## _GET_INSTANCE_GUID

```c
// 0xCF9E785D13044A44
Entity _GET_INSTANCE_GUID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A834A0",
 "calls": 41,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "Lock-free: instance pool 14a922ec8 (index<<8|generation; pool of the _SET_INSTANCE_* natives) returns the 16-byte guid at record +0x8 (2 cells), zero when stale; scripts store it as Guid. Sorts _GET_INSTANCE_GUID_FROM_KEY < x < _GET_INSTANCE_ITEM_DATABASE_KEY."
}
```
