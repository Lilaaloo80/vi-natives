---
ns: POPULATION
aliases: ["PLAYABLE_CHARACTER_SWITCH_ALLOWED"]
confidence: rage.tools iter2-medium
---
## _POPULATION_IS_PERSCHAR_PLACEMENT_ACTIVE

```c
// 0x856018E0E00F1318
BOOL _POPULATION_IS_PERSCHAR_PLACEMENT_ACTIVE();
```

## Return value

## Research
```json
{
 "rva": "0x04BD37C0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "Returns DAT_14a4b9c50 current slot pointer (+0x290/+0x298 chosen by +0x2b1) != 0; story000 returns state 6 when true. Sorts after its _IS_PERSCHAR_PLACED sibling."
}
```
