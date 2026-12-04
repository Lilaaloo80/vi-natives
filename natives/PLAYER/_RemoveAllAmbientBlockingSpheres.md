---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_ALL_AMBIENT_BLOCKING_SPHERES

```c
// 0xC450180DA3DD9F1F
void _REMOVE_ALL_AMBIENT_BLOCKING_SPHERES();
```

## Research
```json
{
 "rva": "0x045053B0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "FUN_144513740 walks the 0x20-byte sphere list at 0x149e439b0, calls FUN_142d088b0(centre, radius, 1) on each entry, then zeroes the count 0x149e439a4; called in cleanup after _DISABLE_PLAYER_INTERACTIVE_FOCUS_PRESET."
}
```
