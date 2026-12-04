---
ns: GRAPHICS
aliases: ["_RELEASE_POSTFX"]
confidence: rage.tools iter1-high
---
## _RELEASE_ANIMPOSTFX_STACKHASH

```c
// 0xDF7A164CC7262AF0
void _RELEASE_ANIMPOSTFX_STACKHASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C107E0",
 "calls": 33,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C107E0->0x03C2A240: queues animpostfx cmd 5 slot 0x14 (0x142910c40) on 0x14ab76148/58; 33 calls immediately after _ANIMPOSTFX_STOP_STACKHASH_POSTFX and ANIMPOSTFX_IS_PRELOADING_BY_STACKHASH on same hash. Fixes window violation before RELEASE_BINK_MOVIE."
}
```
