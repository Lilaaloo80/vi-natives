---
ns: ITEMDATABASE
aliases: ["_GET_INVENTORY_GUID_FROM_KEY"]
confidence: rage.tools estimate low
---
## _GET_INSTANCE_GUID_FROM_KEY

```c
// 0x2C6B60F41C27E554
Entity _GET_INSTANCE_GUID_FROM_KEY(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83450",
 "calls": 15,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: u32 key -> hash map 14a922c18/c20 -> record ptr, returns its 16-byte guid (2 cells, zero if absent); scripts compare it with a guid. Sorts before sibling _GET_INSTANCE_GUID (longer form first); KEY guessed."
}
```
