---
ns: CLOCK
confidence: rage.tools iter1-high
---
## _SET_SECONDS_OF_SECONDS_SINCE_BASE_YEAR

```c
// 0xAF864E5A1784B7A6
void _SET_SECONDS_OF_SECONDS_SINCE_BASE_YEAR(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD8910",
 "calls": 7,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03CD8910->0x145dad1a0 splits timestamp, sets seconds via SharedBy8_SetClockTime(&t,h,m,sec,0) and re-encodes from 1970 (0x7b2); paired with _SET_HOURS/_MINUTES/_MONTH/_YEAR_OF_SECONDS_SINCE_BASE_YEAR. Proves win_hi SET_PED_WALLA_DENSITY (0x03CD8960) is a C++ bump."
}
```
