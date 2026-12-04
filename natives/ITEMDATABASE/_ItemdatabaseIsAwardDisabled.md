---
ns: ITEMDATABASE
aliases: ["_ITEMDATABASE_GET_ITEM_UNIQUE_FLAG", "_ITEMDATABASE_GET_ONE_TIME_AWARD"]
confidence: rage.tools estimate low
---
## _ITEMDATABASE_IS_AWARD_DISABLED

```c
// 0x3E2BAA92DAD86190
BOOL _ITEMDATABASE_IS_AWARD_DISABLED(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8DDF0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: award table 14abb81f8 lookup (140312600) -> flag byte +0x10, false if absent; 2nd arg unused. Claim-award flow rejects when set, then rejects if already owned. Sorts before 0xB3F7 (really IS_AWARD_VALID: lookup!=0). Flag meaning guessed"
}
```
