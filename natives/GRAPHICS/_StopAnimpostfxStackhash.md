---
ns: GRAPHICS
aliases: ["_ANIMPOSTFX_STOP_STACKHASH_POSTFX"]
confidence: rage.tools iter1-high
---
## _STOP_ANIMPOSTFX_STACKHASH

```c
// 0x0A91EC79125A3413
void _STOP_ANIMPOSTFX_STACKHASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C17370",
 "calls": 383,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C17370->143c227e0 checks FUN_1428dfcd0, locks 0x14ab76158 and queues stop cmd (src 0x14) via FUN_1428e0150. 383 calls with Hash(\"bullettime\")/Hash(\"player_healthlow\") paired with _PLAY_ANIMPOSTFX_STACKHASH; sits between ANIMPOSTFX_STOP_ALL and STOP_BINK_MOVIE. [RDR2 same native: _ANIMPOSTFX_STOP_STACKHASH_POSTFX] ["
}
```
