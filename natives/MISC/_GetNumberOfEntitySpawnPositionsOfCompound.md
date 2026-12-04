---
ns: MISC
aliases: ["_GET_NUMBER_OF_ENTRY_POINTS_OF_TERRITORY", "_GET_NUMBER_OF_ENTRIES_IN_COMPOUND"]
confidence: rage.tools iter2-medium
---
## _GET_NUMBER_OF_ENTITY_SPAWN_POSITIONS_OF_COMPOUND

```c
// 0x3A0AF4C29C855645
int _GET_NUMBER_OF_ENTITY_SPAWN_POSITIONS_OF_COMPOUND(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0BB60",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "compound record (142ace480) int +0x6c, the count of the 16-byte list +0x70 that _CACHE_SPAWN_POSITION_OF_COMPOUND appends and _CLEAR_SPAWN_POSITIONS_OF_COMPOUND frees; script loops 0..n with 0x6D8E; window ENTITIES_WITH_TAG..FILLED"
}
```
