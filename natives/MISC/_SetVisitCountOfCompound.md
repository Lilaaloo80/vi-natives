---
ns: MISC
confidence: rage.tools iter2-medium
---
## _SET_VISIT_COUNT_OF_COMPOUND

```c
// 0xDA0EE192961DB6EA
void _SET_VISIT_COUNT_OF_COMPOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C169C0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "143c23410: compound record (142afa5f0) int +0x34 = value on change; setter twin of _GET_VISIT_COUNT_OF_COMPOUND (reads +0x34); only caller writes getter+1 once per activation. Sorts after _SET_VALUE_OF_GPS_SETTING. VISIT noun kept from the getter."
}
```
