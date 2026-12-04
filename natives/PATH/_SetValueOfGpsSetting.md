---
ns: PATH
aliases: ["_SET_GPS_SETTING_OVERRIDE", "_SET_SCRIPT_SETTING_OVERRIDE"]
confidence: rage.tools iter1-medium
---
## _SET_VALUE_OF_GPS_SETTING

```c
// 0x54F8BB06CCFEB1E8
void _SET_VALUE_OF_GPS_SETTING(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16970",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C16970->143c23420 gets GPS mgr (140936f40/147bc7e88) settings block and writes {1,value} at +0 (idx 0) or +8 (idx 1); setter twin of 0x8DF6C5F2 (before _GET_VISIT_COUNT_OF_COMPOUND); sorts directly before _SET_VISIT_COUNT_OF_COMPOUND."
}
```
