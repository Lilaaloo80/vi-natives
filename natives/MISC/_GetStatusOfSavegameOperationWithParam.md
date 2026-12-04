---
ns: MISC
aliases: ["_GET_STATUS_OF_SAVE_REQUEST", "_GET_STATUS_OF_REQUEST_IN_SLOT"]
confidence: rage.tools iter2-high
---
## _GET_STATUS_OF_SAVEGAME_OPERATION_WITH_PARAM

```c
// 0x51BF6DDF6E7237B1
int _GET_STATUS_OF_SAVEGAME_OPERATION_WITH_PARAM(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E87CA0",
 "calls": 8,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "slot>1 -> 2; else state of op records 1478b2730/48 that _PLM_QUEUE_SAVEGAME_OPERATION_WITH_PARAM fills; twin _GET_STATUS_OF_SAVEGAME_OPERATION reads 1478b26c0/e0 same way. Longer form sorts before it: _GET_STAT_HASH_KEY < x < that twin."
}
```
