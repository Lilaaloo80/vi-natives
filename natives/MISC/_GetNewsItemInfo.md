---
ns: MISC
confidence: rage.tools iter1-medium
---
## _GET_NEWS_ITEM_INFO

```c
// 0xDE4A3C656620D1D1
Any _GET_NEWS_ITEM_INFO(Hash p0, BOOL* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2600",
 "calls": 8,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03CD2600->143ce1e10 probes SwissTable at 0x1492dfbe8+0x18/+0x20 (0x30B entries) for 5-cell record (default 0x1492dff38) and writes *found. 8 calls in gamemodes.cs/shared.cs feed f_8 to 0xA685; sits after _GET_MONTH_FROM_SECONDS in window."
}
```
