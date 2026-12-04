---
ns: GRAPHICS
aliases: ["FORCE_EXPOSURE_READBACK", "_FORCE_STOP_POSTFX_BY_STACKHASH", "_FORCE_FINISH_ANIMPOSTFX"]
confidence: rage.tools iter2-medium
---
## _FORCE_FINISH_ANIMPOSTFX_STACKHASH

```c
// 0x03A0BBFA38903B3D
void _FORCE_FINISH_ANIMPOSTFX_STACKHASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C088B0",
 "calls": 159,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Queues animpostfx request type 3 (hash + viewport id) on the 0x14ab76148 queue; preload=1, stop=4, release=5 share it. Scripts: if _IS_ANIMPOSTFX_STACKHASH_PLAYING(h) this(h). Stackhash noun from siblings; FORCE_FINISH verb inferred."
}
```
