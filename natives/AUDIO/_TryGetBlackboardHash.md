---
ns: AUDIO
aliases: ["_TRY_GET_CHARACTER_MEMORY_HASH", "_TRY_GET_PERSCHAR_HASH"]
confidence: rage.tools r1-medium
---
## _TRY_GET_BLACKBOARD_HASH

```c
// 0x9BD692EF6B654CDC
BOOL _TRY_GET_BLACKBOARD_HASH(Hash p0, Hash p1, Hash* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BFA430",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Looks up (group,key) type 1 in map 147efe980, writes the stored hash, returns found: getter twin of ED6B _ADD_BLACKBOARD_HASH; scripts then remove the pair with BF1F. Noun matched to setters. Fits TRIGGER..TURN."
}
```
