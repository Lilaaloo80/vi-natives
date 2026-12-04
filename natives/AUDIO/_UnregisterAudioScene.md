---
ns: AUDIO
aliases: ["_UNREGISTER_AUDIO_BANK_REQUEST"]
confidence: rage.tools r1-medium
---
## _UNREGISTER_AUDIO_SCENE

```c
// 0x8B892584415E06FD
void _UNREGISTER_AUDIO_SCENE(Hash requestHash);
```

## Parameters
* **requestHash**:

## Research
```json
{
 "rva": "0x04BFA8C0",
 "calls": 18,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Erases the hash from map 147efe930, freeing its 0x20 entry: inverse of 53B5, which inserts it; IS_AUDIO_SCENE_ACTIVE reads that map. Scripts pair 53B5/8B89 on one hash. Mirrors register block order. GTA V UNREGISTER_SCRIPT_WITH_AUDIO is an argless nullsub."
}
```
