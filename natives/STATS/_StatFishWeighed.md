---
ns: STATS
confidence: rage.tools exe-ghidra-medium
---
## _STAT_FISH_WEIGHED

```c
// 0xF43F1E4BF0A2108C
void _STAT_FISH_WEIGHED(Hash species, int id, float weightLb);
```

## Parameters
* **species**:
* **id**:
* **weightLb**:

## Research
```json
{
 "rva": "0x04463790",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Posts message 0xc3 (two ints + float) via 143335110; the one shared.story000 caller passes weight / 0.45359236 (kg to lb); species word a guess"
}
```
