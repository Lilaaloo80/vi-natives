---
ns: PERSCHAR
aliases: ["_PAUSE_PERSCHAR_TASKING"]
confidence: rage.tools iter2-medium
---
## _PAUSE_PERSISTENT_CHARACTER_SPAWN

```c
// 0x418F643703392472
void _PAUSE_PERSISTENT_CHARACTER_SPAWN(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BD2C80",
 "calls": 46,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "By-handle twin of 0x42C4: sets spawn-block +0x1a0 = 1 over the node tree and cancels the pending spawn; undone by 0x21705. Used at cleanup instead of despawn. Sorts after the +0x1a2 setter 0x5B6E, before _PED_ADD_TO_RELATIONSHIP_GROUP."
}
```
