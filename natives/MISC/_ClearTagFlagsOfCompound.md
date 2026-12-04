---
ns: MISC
aliases: ["_CLEAR_STATE_FLAG_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _CLEAR_TAG_FLAGS_OF_COMPOUND

```c
// 0xED8DCFCD7DCDCE0C
void _CLEAR_TAG_FLAGS_OF_COMPOUND(Hash compound, int flags);
```

## Parameters
* **compound**:
* **flags**:

## Research
```json
{
 "rva": "0x03C066A0",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: clears mask bits of compound record +0x30, posting event 1 on change; clear twin of 0xA88D (OR into +0x30). STATE_FLAG is the +4 bitset of 0x36F1/0xCF5D, so noun changed; TAG fits SPAWN_POSITIONS < x < CLEAR_TIMECYCLE_MODIFIER and 0xA88D's slot."
}
```
