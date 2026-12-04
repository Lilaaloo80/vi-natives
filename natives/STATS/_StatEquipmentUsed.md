---
ns: STATS
confidence: rage.tools exe-ghidra-medium
---
## _STAT_EQUIPMENT_USED

```c
// 0x9C0B22273BD19545
void _STAT_EQUIPMENT_USED(Hash equipment, int count);
```

## Parameters
* **equipment**:
* **count**:

## Research
```json
{
 "rva": "0x044636E0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts a two-int stats message (143328790); gamemodes calls it with (Hash(\"MetalDetector\"), 1) right after a collectable is found"
}
```
