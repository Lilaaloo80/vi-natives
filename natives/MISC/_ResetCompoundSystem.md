---
ns: MISC
aliases: ["RESET_DISPATCH_IDEAL_SPAWN_DISTANCE", "_RESET_COMPOUND_STATE_DATA"]
confidence: rage.tools iter2-medium
---
## _RESET_COMPOUND_SYSTEM

```c
// 0x8CC2E8FC66770666
void _RESET_COMPOUND_SYSTEM();
```

## Research
```json
{
 "rva": "0x03C11CE0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "No args: empties and frees every compound table (0x147bd1c58..c98: event times, snapshots, compound map 1c78/80, faction registry 1c88/90); called from a cleanup Method_8 in shared.cs. ResetCarriable..<NAME<ResetEntityAlpha"
}
```
