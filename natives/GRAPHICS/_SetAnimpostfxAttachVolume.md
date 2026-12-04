---
ns: GRAPHICS
aliases: ["_SET_ANIMPOSTFX_INT_PARAM", "_SET_ANIMPOSTFX_STACKHASH_ATTACH_VOLUME"]
confidence: rage.tools iter1-medium
---
## _SET_ANIMPOSTFX_ATTACH_VOLUME

```c
// 0xBA6669384FF81113
void _SET_ANIMPOSTFX_ATTACH_VOLUME(Hash p0, int p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C124B0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C124B0->0x03C286C0: queues animpostfx cmd 0xd slot 0x14 (0x1429115a0) on 0x14ab76148/58 with (hash, (u8)type, id); meditationminigame calls right after _SET_VOLUMETRIC_POSTFX_PARAMS(2, id, ...). Sorts before _SET_ANIMPOSTFX_POSITION. Not SEETHROUGH_SET_COLOR_NEAR."
}
```
