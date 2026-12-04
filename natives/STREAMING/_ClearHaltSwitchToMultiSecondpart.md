---
ns: STREAMING
aliases: ["_CLEAR_HANDOFF_FLAG_E"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_SWITCH_TO_MULTI_SECONDPART

```c
// 0xCDF4D1D82322E8B4
void _CLEAR_HALT_SWITCH_TO_MULTI_SECONDPART();
```

## Research
```json
{
 "rva": "0x0445CCB0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Same guard, clears bit 0x1 of multi-switch halt flags 1476d4c40; story000 calls it once IS_SWITCH_TO_MULTI_FIRSTPART_FINISHED. Order _CLEAR_HALT_PAN < x < _CLEAR_HANDOFF_* rules out a _CLEAR_HALT_MULTI_SECONDPART spelling."
}
```
