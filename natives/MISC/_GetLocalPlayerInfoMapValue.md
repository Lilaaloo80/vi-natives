---
ns: MISC
aliases: ["GET_LOCKON_TARGET_IS_VALID"]
confidence: rage.tools estimate low
---
## _GET_LOCAL_PLAYER_INFO_MAP_VALUE

```c
// 0xD23AE8BF4D6DF467
BOOL _GET_LOCAL_PLAYER_INFO_MAP_VALUE(int p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044FFC60",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: location swiss map *0x149e25720 (1456b3cf0) by id, out = int at entry +0x28, false if absent; shared location class Method_10. Noun forced by order: sits between _GET_LOCAL_PLAYER_IGNORED_BY_ENTITY and ..._INPUT_FOR_INTERACTION."
}
```
