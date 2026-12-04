---
ns: PED
aliases: ["_UNLOAD_ALL_PENDING_ASSETS", "_UNDO_ALL_ENTITY_GROUP_LINKS"]
confidence: rage.tools estimate low
---
## _UNDO_ALL_TRACKED_PED_TYPES

```c
// 0xA69C6CB4B1160F03
void _UNDO_ALL_TRACKED_PED_TYPES();
```

## Research
```json
{
 "rva": "0x03CD99C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: under lock 0x1492e1d50 runs 143b2af00 (the same unlink body as 0xC846) on every id of active ped list 0x1492e1db0, then frees the list. shared.cs calls it with 0xA47B when clearing all trackers."
}
```
