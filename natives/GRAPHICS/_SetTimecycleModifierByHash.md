---
ns: GRAPHICS
aliases: ["SET_TIMECYCLE_MODIFIER"]
confidence: rage.tools r2-medium
---
## _SET_TIMECYCLE_MODIFIER_BY_HASH

```c
// 0xDF6B189FEBC2F881
void _SET_TIMECYCLE_MODIFIER_BY_HASH(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C16530",
 "calls": 47,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Demoted: maps a 32-bit modifier hash to an index (stored beside strength), resets transition index -1. Not the carried SET_TIMECYCLE_MODIFIER (its GTA V/RDR2 hash absent) and sorts before proven ..._STRENGTH, so C++ name is longer."
}
```
