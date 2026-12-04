---
ns: INVENTORY
aliases: ["INVENTORY_GET_OBJECT_INVENTORY_ID"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_LISTENER_CREATE

```c
// 0xE34EDF9C15A49831
int _INVENTORY_LISTENER_CREATE(Any* p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8ADB0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Two script delegates (1-arg and 3-arg) registered via 142ed9ad0 in a free slot of the 2-entry table 0x1498f7f60; returns slot or -1. Global twin of CHANGE_LISTENER_CREATE (per inventory, 20 slots); 0x54BB destroys it. Exe IsWeapon..<X<Lookup"
}
```
