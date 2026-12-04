---
ns: HUD
aliases: ["_RECORD_STORED_MESSAGE"]
confidence: rage.tools iter2-medium
---
## _RECORD_MESSAGE_HISTORY_ENTRY

```c
// 0x14EE85DCABFB012E
void _RECORD_MESSAGE_HISTORY_ENTRY(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C1ED0",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "copies a _SERIALIZE_SCRIPT_OBJECT blob into the 100-entry, 32 KB ring at *0x149e24dc8 with per-type counts, when enabled; shared logs type-2 HUD messages instead of showing them when _IS_USER_SETTING_DISABLED. Between _REACT_TO_PED and REMOVE_BLIP"
}
```
