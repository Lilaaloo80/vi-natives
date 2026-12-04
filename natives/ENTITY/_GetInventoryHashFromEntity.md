---
ns: ENTITY
confidence: rage.tools estimate low
---
## _GET_INVENTORY_HASH_FROM_ENTITY

```c
// 0x083361F73537FD2C
Hash _GET_INVENTORY_HASH_FROM_ENTITY(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044BE810",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: dynamic entity item comp (144fa4e80 accessor) key via 142ffa4f0, default 0x039094F0 when absent, 0 for no entity; co-occurs with _ITEMDATABASE_IS_KEY_VALID. Window forces GET_I[a-r]*, so not GET_ITEM_*; noun guessed."
}
```
