---
ns: AUDIO
aliases: ["_TRY_GET_CHARACTER_MEMORY_BOOL", "_TRY_GET_PERSCHAR_BOOL"]
confidence: rage.tools r1-medium
---
## _TRY_GET_BLACKBOARD_BOOL

```c
// 0xBA3C26DCA234FADA
BOOL _TRY_GET_BLACKBOARD_BOOL(Hash p0, Hash p1, BOOL* p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04BFA370",
 "calls": 10,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Looks up (group,key) type 0 in map 147efe980, writes the stored bool, returns found: getter twin of BC14 _ADD_BLACKBOARD_BOOL. Groups are not audio items (0xD980A72D, 0x571BDCE9); noun matched to setters. Fits TRIGGER..TURN."
}
```
