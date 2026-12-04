---
ns: GRAPHICS
aliases: ["_ANIMPOSTFX_STOP_TAG"]
confidence: rage.tools iter1-high
---
## _STOP_ALL_ANIMPOSTFX_BY_TAG

```c
// 0xABE54678528B3DD5
void _STOP_ALL_ANIMPOSTFX_BY_TAG(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C172E0",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C172E0->143c227f0 locks 0x14ab76158 and queues 0x50B postfx stop cmd (src 0x14) via FUN_1428f87e0. Takes tag hashes in arcadegamehunter.cs; sits in START_SCRIPT_FIRE..STOP_BINK_MOVIE before ANIMPOSTFX_STOP_ALL, matching RDR2 _ANIMPOSTFX_STOP_TAG. [RDR2 same native: _ANIMPOSTFX_STOP_TAG] [RDR2 same native: _ANIMPOST"
}
```
