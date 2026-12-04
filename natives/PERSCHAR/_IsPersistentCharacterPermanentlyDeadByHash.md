---
ns: PERSCHAR
aliases: ["IS_PERSCHAR_ALLOWED_TO_SPAWN", "_IS_PERSISTENT_CHARACTER_INFO_SPAWNED"]
confidence: rage.tools r1-high
---
## _IS_PERSISTENT_CHARACTER_PERMANENTLY_DEAD_BY_HASH

```c
// 0x16DF3E8BC4D96160
BOOL _IS_PERSISTENT_CHARACTER_PERMANENTLY_DEAD_BY_HASH(Hash persCharHash);
```

## Parameters
* **persCharHash**:

## Return value

## Research
```json
{
 "rva": "0x04BD1ED0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Perschar by hash -> +0x158 state byte +0x12, the byte only _SET_PERSCHAR_PERMANENTLY_DEAD(_BY_HASH) set (0x98EC sets it only if info +0x113 allows); it blocks respawn (1458064f0). Not 'spawned'. ByHash before plain twin; Dead<EntityReady<x<Valid."
}
```
