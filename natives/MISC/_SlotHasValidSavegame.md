---
ns: MISC
aliases: ["_SHOULD_USE_SAVE_SLOT"]
confidence: rage.tools estimate low
---
## _SLOT_HAS_VALID_SAVEGAME

```c
// 0xAF10CDDE830690ED
BOOL _SLOT_HAS_VALID_SAVEGAME(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E92500",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: false for slot > 1, else maps the slot (helper of _GET_STATUS_OF_SAVEGAME_OPERATION) and reads a per-slot byte at 1478b2678; scripts cancel _PLM savegame operations for the slot when it is false. Sorts after _SIGNAL_SCRIPT_SHUTDOWN_COMPLETE."
}
```
