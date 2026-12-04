---
ns: INVENTORY
confidence: rage.tools estimate low
---
## _SHOULD_INVENTORY_USE_MISSION_INVENTORY

```c
// 0xFCB571B66B36854D
BOOL _SHOULD_INVENTORY_USE_MISSION_INVENTORY();
```

## Return value

## Research
```json
{
 "rva": "0x03E92290",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns flag byte +0x77a3 of inventory manager 0x14a922bd8 under its reader lock (same byte _CHECK_MISSION_INVENTORY_ACTIVE reads); script bails before _INVENTORY_USE_MISSION_INVENTORY when set. Exe SetupScriptThread..<X<ShouldLaw..; noun guess"
}
```
