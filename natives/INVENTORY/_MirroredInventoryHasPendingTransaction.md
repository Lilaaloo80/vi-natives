---
ns: INVENTORY
aliases: ["_LOOKUP_INVENTORY_PENDING_TRANSACTION"]
confidence: rage.tools estimate low
---
## _MIRRORED_INVENTORY_HAS_PENDING_TRANSACTION

```c
// 0xC64DB284D4D105EB
BOOL _MIRRORED_INVENTORY_HAS_PENDING_TRANSACTION(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8E650",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: resolves the inventory (mirroring helpers), then scans the 0x68-byte pending-request table that _INVENTORY_LOOKUP_ITEMS_ASYNC appends to for +0x28==id and +0x2c==-1; mirrored-inventory script class skips work while true. Noun guessed"
}
```
