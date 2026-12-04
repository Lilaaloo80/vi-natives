---
ns: MISC
aliases: ["_IS_LOCAL_PLAYER_CONTROL_ON", "_IS_LOCKED_COMPOUND_PRESENT"]
confidence: rage.tools estimate low
---
## _IS_LOCAL_PLAYER_IN_ANY_COMPOUND

```c
// 0x9F09554B2B2A8CCD
BOOL _IS_LOCAL_PLAYER_IN_ANY_COMPOUND();
```

## Return value

## Research
```json
{
 "rva": "0x03C0ECD0",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: walks every compound record, true if bit 0 of the record bitset (written by 0xBA02) is set. Script sets bits 0/1 via 0xBA02 when the local player enters and toggles goal context 0xCF9DEF17 only when this is false."
}
```
