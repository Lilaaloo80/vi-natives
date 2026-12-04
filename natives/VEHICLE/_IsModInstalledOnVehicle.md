---
ns: VEHICLE
aliases: ["IS_MOD_SLOT_EQUIPPED"]
confidence: rage.tools estimate low
---
## _IS_MOD_INSTALLED_ON_VEHICLE

```c
// 0x2A3EF9B7C56C783A
BOOL _IS_MOD_INSTALLED_ON_VEHICLE(Vehicle p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04A89070",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: vehicle item comp (0x1e) +0x2e0 key binary-searched in item table 14a922f20; if item +0x19==1 its list is tested (1432ec820) against the hash. shared.cs wraps it as a bool after a nonzero hash check. Sorts before _IS_MOD_ITEM_FOR_CHASSIS_SLOT."
}
```
