---
ns: INVENTORY
aliases: ["_INVENTORY_QUERY_ID_VALID"]
confidence: rage.tools estimate low
---
## _INVENTORY_IS_MISSION_INVENTORY_ID_VALID

```c
// 0x59AA21A0E6CDE74E
BOOL _INVENTORY_IS_MISSION_INVENTORY_ID_VALID(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8AB20",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: true for an id outside the managed class, else only if the mission manager's table (+0x1c/+0x20, 0x18-byte records of 12-byte id entries) lists it; shared.cs tests it with 0xDD3C and !RESERVED before 0xDFD7."
}
```
