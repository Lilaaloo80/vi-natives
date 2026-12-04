---
ns: PED
aliases: ["_RESET_DAMAGE_STATE_OF_PED", "_RESET_CURRENT_PED_STATE"]
confidence: rage.tools iter2-medium
---
## _RESET_BUDDY_AREAS

```c
// 0xDFF0F2C237224174
void _RESET_BUDDY_AREAS(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD60B0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves the ped's buddy component (getter shared with _ADD_BUDDY_AREA/_BUDDY_ADD_PED) and zeroes +0x650, the count of 0x30-byte areas _ADD_BUDDY_AREA appends (max 32). Scripts call it on partner/perschar peds in cleanup."
}
```
