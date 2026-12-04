---
ns: MISC
confidence: rage.tools estimate low
---
## _IS_STARTUP_SEQUENCE_PENDING

```c
// 0xF8878CED629208B4
BOOL _IS_STARTUP_SEQUENCE_PENDING();
```

## Return value

## Research
```json
{
 "rva": "0x03E93630",
 "calls": 4,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns byte 0x1498F84AA; static writers show a 3-step state machine (0x1471275F8) setting it 1 while step 1 waits and 0 at step 2/reset; scripts bail out while true. Window IS_INTERIOR_ENTITY_SET_ACTIVE..SET_INTERIOR_ACTIVE; noun a guess"
}
```
