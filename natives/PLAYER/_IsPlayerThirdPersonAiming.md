---
ns: PLAYER
confidence: rage.tools estimate low
---
## _IS_PLAYER_THIRD_PERSON_AIMING

```c
// 0xFC9DAA97C5BAA3B1
BOOL _IS_PLAYER_THIRD_PERSON_AIMING();
```

## Return value

## Research
```json
{
 "rva": "0x045034B0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: true when global object 0x149276d20 or 0x149276d48 exists with byte +0x10 set; one photo-mode launch site stores it and gates _IS_OEM_CONSOLE_MODE on it. Noun kept from prior reading, unproven. Order IS_PLAYER_TELEPORT_ACTIVE.._TRANSIENT_FLAG_SET"
}
```
