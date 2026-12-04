---
ns: MISC
aliases: ["_CHECK_CARRIABLE_FOR_ENTITY"]
confidence: rage.tools estimate low
---
## _CHECK_LOOT_TABLE_FOR_ENTITY

```c
// 0x1AF16A33F5E8CA9A
Any _CHECK_LOOT_TABLE_FOR_ENTITY(Hash p0, Ped p1, Entity p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03E82DF0",
 "calls": 7,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "LOW: builds a script array (type 0x085F126B3EB7DAED) from loot evaluator 141c0ffa0 run on the model's +0x68 table for (ped, entity), same evaluator D23A uses; huntercontact bails on 0. CheckAndReserveId < x < CheckMissionInventoryActive."
}
```
