---
ns: PED
aliases: ["_GET_PED_ITEM_TYPE", "_GET_PED_KNOWN_LOOT_TABLE"]
confidence: rage.tools iter2-medium
---
## _GET_PED_KNOWN_LOOT_TABLES

```c
// 0xF70DA920004908BA
Any _GET_PED_KNOWN_LOOT_TABLES(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BCD140",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns two hashes: loot table from model/override (SCRIPT_OVERRIDE_ENTITY_LOOT_TABLE_PERMANENT lookup) or personality record, plus the record's second table. shared.cs checks both in an enum, calls SET_LOOTING_FLAG 1/2/3 when empty. 'Known' fills the window."
}
```
