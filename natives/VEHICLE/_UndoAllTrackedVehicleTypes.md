---
ns: VEHICLE
aliases: ["_UNLOAD_ALL_PENDING_REQUESTS", "_UNDO_ALL_PED_GROUP_LINKS"]
confidence: rage.tools estimate low
---
## _UNDO_ALL_TRACKED_VEHICLE_TYPES

```c
// 0xA47B83E466CA7A14
void _UNDO_ALL_TRACKED_VEHICLE_TYPES();
```

## Research
```json
{
 "rva": "0x03CD9A00",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: 143cdb770 zeroes and frees active vehicle list 0x1492e1dc0 (filled by 0x11DF). Always called right after 0xA69C, its ped twin."
}
```
