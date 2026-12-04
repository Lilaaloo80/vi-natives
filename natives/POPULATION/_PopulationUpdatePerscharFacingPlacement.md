---
ns: POPULATION
aliases: ["PROTAGONIST_IS_SWITCHING"]
confidence: rage.tools estimate low
---
## _POPULATION_UPDATE_PERSCHAR_FACING_PLACEMENT

```c
// 0x306AFA331466B2DB
BOOL _POPULATION_UPDATE_PERSCHAR_FACING_PLACEMENT();
```

## Return value

## Research
```json
{
 "rva": "0x04BD3960",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: needs +0x2ac != -1; selects slot 1 (+0x2b1=1, the facing/reference slot of PLACE_PERSCHAR_AT_COORDS_FACING), sums point distances to the chosen index, marks slot+400 bit 0x10, writes it to the entity; slot-1 twin of 0xCD61"
}
```
