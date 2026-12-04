---
ns: MISC
confidence: rage.tools iter1-medium
---
## _GET_NEXT_NEWS_ITEM_TO_DELIVER

```c
// 0xB4AE3238384F9D22
Hash _GET_NEXT_NEWS_ITEM_TO_DELIVER(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD26C0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03CD26C0->143ce1dd0 takes 2-cell script span {ptr,count}, picks random start in 0x1492dfbe8 SwissTable via PRNG 0x146df5b88, returns first enabled entry (+0x38==1) absent from span (else 0). Called on timer in shared.cs:768470; sits between 0xA685 and 0xA536."
}
```
