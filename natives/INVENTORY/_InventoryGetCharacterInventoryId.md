---
ns: INVENTORY
aliases: ["_INVENTORY_GET_BASE_INVENTORY_ID"]
confidence: rage.tools iter2-medium
---
## _INVENTORY_GET_CHARACTER_INVENTORY_ID

```c
// 0x1D700EA3D8997483
int _INVENTORY_GET_CHARACTER_INVENTORY_ID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8A020",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Inverse of _INVENTORY_GET_MISSION_INVENTORY_ID: unmanaged id -> -1, non-reserved id -> itself, reserved (mission) id -> its pair from table +0x2c/+0x30; scripts call it only when _INVENTORY_IS_RESERVED_INVENTORY_ID holds."
}
```
