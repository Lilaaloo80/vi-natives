---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_FORCE_PLAYER_CHEAT_FLAG

```c
// 0x080FFE81EDA3499E
void _SET_FORCE_PLAYER_CHEAT_FLAG(Player p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E905E0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: twin of 0xFC2F on bit 5 of the same obfuscated player-info cheat byte +0x10a; story000 cheat 0xFB44E82B (mask 2) sets 1/0 unconditionally. Window SetForceLawIgnorePed < x < SetForceSuppressCrimes forces SET_FORCE_*; cheat unread."
}
```
