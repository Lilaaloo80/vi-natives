---
ns: PLAYER
confidence: rage.tools iter1-medium
---
## _HOLD_INTERACTION

```c
// 0x5CFF2D77BF7C43F5
void _HOLD_INTERACTION(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04502840",
 "calls": 162,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04502840->FUN_145e53e10: FUN_1409e4c30 resolves class 0xD5CBB7E8 interaction and sets bit 2 (|4) of +0x8C; counterpart of 0xD54B365970D5FA20 (clears bit 2); 162 calls (e.g. 0x72A2CB3C on Hash(\"taunt\") before _HALT_INTERACTION). Not jump suppression."
}
```
