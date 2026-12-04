---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_AMBIENT_FLAG_ENABLED

```c
// 0xAFC818779E5946F7
void _SET_AMBIENT_FLAG_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C1A4A0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: index < 7, system 0x37 (class 0xA6D9BAFA) bitset at +0x98 obj: clears the bit when TRUE, sets it when FALSE; scripts pass (5,0)/(3,0) on entry, (5,1)/(3,1) on exit. Sorts SET_ALL_SCRIPT_AREAS_DISABLED..SET_AREA_DATA_BOOL; noun a guess"
}
```
