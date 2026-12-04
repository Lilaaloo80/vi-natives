---
ns: GRAPHICS
confidence: rage.tools iter2-medium
---
## _OVERRIDE_PROP_VISIBILITY_GROUP_ITEM

```c
// 0xB8D9D4CC1D4995AA
void _OVERRIDE_PROP_VISIBILITY_GROUP_ITEM(Hash p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C0F970",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Finds item in 1475289a0, group via 141616bc0, sets bit0 of +0x14 of the group's 0x18-byte entries for that item, recursing child groups; per-item twin of _OVERRIDE_PROP_VISIBILITY_GROUP (same tables), sorts just before it."
}
```
