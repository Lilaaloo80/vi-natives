---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_GLOBAL_ENTITY_LIMIT

```c
// 0x2C292C22B1BE19CE
void _SET_GLOBAL_ENTITY_LIMIT(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8FA50",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: global 146bce960 = min(n,256), 24 when negative; 141a442b0 lets a per-frame counter run up to it before activating (vfunc +0x180). Heist sets 32, cleanup -1; _SET_GLOBAL_RACE_MODE calls the same setter with 32/-1. Noun guessed."
}
```
