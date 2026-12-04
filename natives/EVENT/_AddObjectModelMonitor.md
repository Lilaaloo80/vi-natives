---
ns: EVENT
aliases: ["_ADD_MODEL_TO_EVENT_MONITOR"]
confidence: rage.tools iter1-medium
---
## _ADD_OBJECT_MODEL_MONITOR

```c
// 0x9BB568019F752C95
void _ADD_OBJECT_MODEL_MONITOR(Hash p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C04A70",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C04A70->0x141bba720 inserts (modelHash,b1,b2) into 24B-entry monitor list 0x147bc4f20 (paired w/ 0x03C11280 in story000 damage handler; RDR3 _ADD_MODEL_TO_EVENT_MONITOR). 0x03C049B0 is C++ bump; true win ADD_EXPLOSION..ADD_OWNED_EXPLOSION & after 0x03C11220 in REMOVE. [RDR2 same native: _ADD_MODEL_TO_EVENT_MONITOR]"
}
```
