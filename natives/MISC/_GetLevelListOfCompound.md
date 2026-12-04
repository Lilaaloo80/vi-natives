---
ns: MISC
aliases: ["_GET_LEVELS_OF_TERRITORY"]
confidence: rage.tools estimate low
---
## _GET_LEVEL_LIST_OF_COMPOUND

```c
// 0x42941DA5FAB0C91A
Any _GET_LEVEL_LIST_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B730",
 "calls": 3,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: compound record (142afa5a0) array view {ptr +0xc0, count +0xc8, elem 0x1c}; scripts pick the 28-byte entry whose key equals the compound level and use its +8 as the level key for 0x6A19. Sorts GET_LAST_ENTITY_TO_DAMAGE_ENTITY < x < _GET_LINKED.."
}
```
