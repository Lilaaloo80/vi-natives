---
ns: PED
confidence: rage.tools estimate low
---
## _SET_FRIEND_PED_MODE_FLAG

```c
// 0xA222228308F4B874
void _SET_FRIEND_PED_MODE_FLAG(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E90680",
 "calls": 6,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: resolves ped, writes bool to byte +0x3ba of its outfit/kit component (accessor shared with _REMOVE_OUTFIT_KIT_FROM_PED), beside +0x3b9 that 0x1DE2 writes; ufoseeker sets it on companion ped in mode 2 and via a timer pair. Meaning unread."
}
```
