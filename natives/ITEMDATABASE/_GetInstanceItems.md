---
ns: ITEMDATABASE
aliases: ["GET_IMPOUND_SLOTS_COUNT"]
confidence: rage.tools iter2-medium
---
## _GET_INSTANCE_ITEMS

```c
// 0xAE754FE0CAE78C11
Any _GET_INSTANCE_ITEMS();
```

## Return value

## Research
```json
{
 "rva": "0x04A836C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "No args: builds a script array (type 0xED3BC7484B4A230A) with a handle for every live record of instance pool 14a922ec8; gamemodes returns it (null -> empty). Sorts after ..._WAITING_FOR_CONTENT, before _GET_INTERIOR_DIRT_LEVEL."
}
```
