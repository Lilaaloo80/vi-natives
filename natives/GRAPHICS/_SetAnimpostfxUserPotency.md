---
ns: GRAPHICS
aliases: ["_ANIMPOSTFX_SET_POTENCY", "_SET_ANIMPOSTFX_STACK_POTENCY", "_SET_ANIMPOSTFX_STACKHASH_SLOT_POTENCY"]
confidence: rage.tools iter1-medium
---
## _SET_ANIMPOSTFX_USER_POTENCY

```c
// 0xE923AD9F068D0F54
void _SET_ANIMPOSTFX_USER_POTENCY(Hash p0, int p1, float p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C12660",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C12660->0x03C28620: queues animpostfx cmd 0xb slot 0x14 (0x142911250) on 0x14ab76148/58 with (hash, (u8)index, potency); gamemodes photo mode sets float sliders 0..2 on postfx hashes. Sorts after _SET_ANIMPOSTFX_TRANSITION_PARAMS. Not SEETHROUGH_SET_COLOR_NEAR. [RDR2 same native: _ANIMPOSTFX_SET_POTENCY] [RDR2 same"
}
```
