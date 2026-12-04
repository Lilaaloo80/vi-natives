---
ns: INVENTORY
confidence: rage.tools estimate low
---
## _CHECK_MISSION_INVENTORY_ACTIVE

```c
// 0xF67692D39CA33C5A
BOOL _CHECK_MISSION_INVENTORY_ACTIVE(BOOL p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E82E60",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: reads manager 0x14a922bd8 +0x77a3 (= _SHOULD_INVENTORY_USE_MISSION_INVENTORY) and +0x7794 under its lock; with TRUE also checks the held item against the mission inventory. Scripts return 0 when false before _INVENTORY_USE_MISSION_INVENTORY."
}
```
