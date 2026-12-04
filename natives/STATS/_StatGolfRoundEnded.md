---
ns: STATS
confidence: rage.tools exe-ghidra-medium
---
## _STAT_GOLF_ROUND_ENDED

```c
// 0x0EC0B5A6047BD465
void _STAT_GOLF_ROUND_ENDED(BOOL won, BOOL completed);
```

## Parameters
* **won**:
* **completed**:

## Research
```json
{
 "rva": "0x044638A0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Posts message 0xb8 (two bytes) via 143333cb0; golf program calls (0,0) on cleanup when Global_190 (course set by the round start) is non-zero and clears it, or with result flags at the end"
}
```
