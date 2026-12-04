---
ns: ITEMDATABASE
confidence: rage.tools estimate low
---
## _GET_INSTANCE_ITEM_HASH

```c
// 0x15A1B2441A62C3A7
Hash _GET_INSTANCE_ITEM_HASH(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A83580",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: validates handle in instance pool 14a922ec8 (pool of _SET_INSTANCE_*), returns u32 at record +4, 0 when stale; gamemodes calls it before headerdata.func_1E8316 on the same instance. Noun follows siblings."
}
```
