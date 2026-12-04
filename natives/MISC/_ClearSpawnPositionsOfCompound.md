---
ns: MISC
confidence: rage.tools iter1-high
---
## _CLEAR_SPAWN_POSITIONS_OF_COMPOUND

```c
// 0x107BB423DDF436EA
void _CLEAR_SPAWN_POSITIONS_OF_COMPOUND(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06650",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x03C06650->0x03c35f80 looks up compound record (0x142ace480, 0x147bd1c80), zeroes +0x68/+0x6c and frees position list +0x70 (paired w/ _CACHE_SPAWN_POSITION_OF_COMPOUND); 0x36E7F7BD.cs calls in cleanup after REMOVE_IPL_HASH. Fits ClearSc..ClearSt micro-window."
}
```
