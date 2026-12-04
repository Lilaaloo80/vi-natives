---
ns: PERSCHAR
aliases: ["_ALLOW_PERSCHAR_TO_DESPAWN", "_ALLOW_PERSCHAR_TO_RECOVER"]
confidence: rage.tools iter2-medium
---
## _ALLOW_PERSISTENT_CHARACTER_SPAWN

```c
// 0x21705E64B07E152E
void _ALLOW_PERSISTENT_CHARACTER_SPAWN(Entity p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BC6840",
 "calls": 308,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "By-handle twin of _ALLOW_PERSCHAR_SPAWN: clears spawn-block byte +0x1a0 (and +0x1a1) over the perschar node tree; undoes 0x418F. 308 calls after _ENABLE_PERSISTENT_CHARACTER. Sorts _ALLOW_PERSCHAR_STREAMING < x < _APPLY_GROUP_FORMATION_FLAG."
}
```
