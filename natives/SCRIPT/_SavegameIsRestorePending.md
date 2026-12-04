---
ns: SCRIPT
aliases: ["_SAVEGAME_IS_PERSCHAR_DATA_VALID"]
confidence: rage.tools estimate low
---
## _SAVEGAME_IS_RESTORE_PENDING

```c
// 0x32F9620FEFF5CD24
BOOL _SAVEGAME_IS_RESTORE_PENDING(Any* p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04461DC0",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: writes global 149df77c8 (set by the savegame manager, cleared by the _ACKNOWLEDGE_*SAVE_DATA* natives) and player ped comp +0x2e40 int +8 to the refs; returns first != 0. Sorts after _SAVEGAME_IS_LOAD_PENDING."
}
```
