---
ns: MISC
confidence: rage.tools iter1-medium
---
## _GET_NEWS_SOURCE_INFO

```c
// 0xA68511918A064CEA
Any _GET_NEWS_SOURCE_INFO(Hash p0, BOOL* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2660",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03CD2660->143ce1de0 binary-searches sorted 0x20B entries at 0x1492dfbe8+8/+0x10 for 3-cell record (default 0x1492dff20) and writes *found. 6 calls in gamemodes.cs keyed by f_8 of 0xDE4A news item record; sits right between 0xDE4A and 0xB4AE."
}
```
