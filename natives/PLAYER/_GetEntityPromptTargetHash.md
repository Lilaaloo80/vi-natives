---
ns: PLAYER
aliases: ["_GET_EQUIPPED_ITEM_HASH_OF_LOCAL_PLAYER"]
confidence: rage.tools estimate low
---
## _GET_ENTITY_PROMPT_TARGET_HASH

```c
// 0x181FBBDEB92ED425
Hash _GET_ENTITY_PROMPT_TARGET_HASH();
```

## Return value

## Research
```json
{
 "rva": "0x04BCAC40",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: local player comp +0x1080, if +0xb4 bit 1 set resolves entity +0xf8 (same as 0x23E1) to its spawn record and returns **(+0x80); story000 stores the nonzero hash. GetEntityPedIs..GetExtended window."
}
```
