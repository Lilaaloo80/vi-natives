---
ns: AUDIO
aliases: ["_ADD_AUDIO_EVENT_WITH_INT", "_ACTIVITY_SEND_EVENT_WITH_HASH"]
confidence: rage.tools r1-medium
---
## _ADD_BLACKBOARD_HASH

```c
// 0xED6B56790E9B61F3
void _ADD_BLACKBOARD_HASH(Hash p0, Hash p1, Hash p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF0820",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Stores a HashString value (maker 142f72aa0) at (group,key) in map 147efe980, type 1, read back by 9BD6. Kept: whole family unified on BLACKBOARD (BC14 setter unchanged; getters/remover renamed). Window holds."
}
```
