---
ns: PLAYER
confidence: rage.tools iter1-medium
---
## _HOLD_INTERACTION_CLEAR

```c
// 0xD54B365970D5FA20
void _HOLD_INTERACTION_CLEAR(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x045027F0",
 "calls": 98,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x045027F0->FUN_145e53e30: FUN_1409e4c30 resolves class 0xD5CBB7E8 interaction and clears bit 2 (&0xFB) of +0x8C; counterpart of 0x5CFF2D77BF7C43F5 (sets bit 2); 98 calls (e.g. 0xE42C3B22 after _GET_HAS_INTERACTION_BEEN_COMPLETED). Not jump suppression."
}
```
