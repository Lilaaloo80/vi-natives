---
ns: MISC
confidence: rage.tools iter1-medium
---
## _IS_TASK_OF_COMPOUND_CONFIRMED

```c
// 0x90D0F9EF97816486
BOOL _IS_TASK_OF_COMPOUND_CONFIRMED(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03C0F0E0",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03C0F0E0->0x03C2B7C0: looks up compound task entry (0x142afa460) and def (0x142afa550) like _IS_TASK_OF_COMPOUND_COMPLETE, checking def+0x10 <= entry ushort[1] (secondary confirmed count). Sorts between _COMPLETE and _SEEN inside IS_SHOCKING..IS_TRACKED_PED."
}
```
