---
ns: MISC
confidence: rage.tools iter2-medium
---
## _SET_ALL_SCRIPT_AREAS_DISABLED

```c
// 0x0888FECCDB7E6084
void _SET_ALL_SCRIPT_AREAS_DISABLED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C1A450",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143c1dc60 stores byte 0x14751aa90 and marks the area registry dirty on change; the per-area disabled check (14537e550, used by _DISABLE_SCRIPT_AREA/_REENABLE_SCRIPT_AREA) treats it as a global override. Scripts set 1 in a sequence, 0 on cleanup"
}
```
