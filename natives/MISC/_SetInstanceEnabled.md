---
ns: MISC
confidence: rage.tools iter1-medium
---
## _SET_INSTANCE_ENABLED

```c
// 0x82C5FC3BCF4C3D2F
void _SET_INSTANCE_ENABLED(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8FE80",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8FE80 (2/0): validates handle in pool 0x14a922ec8 via 0x1415a47d0 and writes bool to record byte +0x50 when changed (read by _GET_INSTANCE_ITEM_VALID). gamemodes.cs toggles it on f_50 beside _SET_INSTANCE_STATE; sits in _SET_INSTANCE_* cluster."
}
```
