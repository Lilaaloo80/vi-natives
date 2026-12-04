---
ns: GRAPHICS
aliases: ["_ANIMPOSTFX_IS_STACKHASH_PLAYING"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_ANIMPOSTFX_STACKHASH_PLAYING

```c
// 0x651F95D81107C58A
BOOL _IS_ANIMPOSTFX_STACKHASH_PLAYING(Hash effect);
```

## Parameters
* **effect**:

## Return value

## Research
```json
{
 "rva": "0x03C0D5F0",
 "calls": 294,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "(hash) -> looks the postfx up in the active list DAT_14ab76268 (1428e0010) and tests it is not finished, as GET_USINGNIGHTVISION does for one fixed hash. Scripts test it before _ANIMPOSTFX_PLAY_TAG / _ANIMPOSTFX_STOP_STACKHASH_POSTFX of the same hash. [RDR2 same native: _ANIMPOSTFX_IS_STACKHASH_PLAYING] [RDR2 same nati"
}
```
