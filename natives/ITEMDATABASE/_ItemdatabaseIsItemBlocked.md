---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_IS_ITEM_CURRENCY"]
confidence: rage.tools iter1-medium
---
## _ITEMDATABASE_IS_ITEM_BLOCKED

```c
// 0x5244C93E0454924A
BOOL _ITEMDATABASE_IS_ITEM_BLOCKED(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03E8DFD0",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x03E8DFD0->0x03E9B440 checks global flag then tests itemKey in {0x86C4F67D,0x06210773,0x38586BE1}; same check blocks 0xF1F9/0x007D cost lookups. gamemodes.cs skips matching items; shared.cs bails on 0x86C4F67D. Window ITEMDATABASE_IS_BUYABLE_AWARD_VALID..LOG10."
}
```
