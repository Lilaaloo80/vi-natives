---
ns: POPULATION
aliases: ["REMOVE_POP_MULTIPLIER_AREA", "_REMOVE_POP_MULTIPLIER_AREA"]
confidence: rage.tools iter1-medium
---
## _REMOVE_POPULATION_REQUEST

```c
// 0xB7E47CDFD0425CF1
void _REMOVE_POPULATION_REQUEST(int id);
```

## Parameters
* **id**:

## Research
```json
{
 "rva": "0x04BD46B0",
 "calls": 25,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BD46B0->FUN_144be54d0 drops/queues int id on population manager DAT_14a4b9c50 (+0x370 map, +0x388/+0x398 lists); scripts pass ids from 0x04BC6630 (0x88A997D7/dirtdiggerdatatheft/clubdeal). Not 2-arg MISC::REMOVE_POP_MULTIPLIER_AREA (0x149269b10 table)."
}
```
