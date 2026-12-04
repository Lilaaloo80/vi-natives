---
ns: WATER
confidence: rage.tools iter2-medium
---
## _SET_GLOBAL_WATER_HEIGHT_OFFSET

```c
// 0x0E6AB09603F21411
void _SET_GLOBAL_WATER_HEIGHT_OFFSET(float p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A8FAF0",
 "calls": 13,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "(float) -> global 14a91d744; water-quad height query 140b746e8 returns quad height (+0x18) plus it, and other water code skips work while it is non-zero; treasurehunterplane eases it back to 0 with a cosine."
}
```
