---
ns: MAP
aliases: ["CLEAR_HAZARDS"]
confidence: rage.tools estimate low
---
## _CLEAR_HASH_TABLES

```c
// 0x02D2C54BC7F55EA8
void _CLEAR_HASH_TABLES();
```

## Research
```json
{
 "rva": "0x0445CE10",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: unless flag 147bdb958 is set, marks every slot of maps 147bd87e0/147bd87f0 empty and zeroes their counts; the same shared.cs class fills them through 0xB288. Window CLEAR_HANDOFF_SWITCH_STATE..CLEAR_HD_AREA; noun a guess."
}
```
