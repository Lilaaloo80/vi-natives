---
ns: PED
aliases: ["_RESET_ALL_ATTACHED_PROPS"]
confidence: rage.tools iter1-medium
---
## _RESET_ALL_PED_PROPS_VISIBILITY

```c
// 0xCAFC7CEBDD4BECF4
void _RESET_ALL_PED_PROPS_VISIBILITY(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C11BD0",
 "calls": 32,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x03C11BD0->0x03C29040: clears +0x53 bit 0x40 on task 0x162 item and calls 0x141d0b690(comp, 2) on up to 6 carried CObjects; inverse of 0x03C119D0 (_REQUEST_PED_ALL_PROPS_VISIBILITY) before _RESET_ATTACH_SLOT_PROPS_VISIBILITY; 32 calls. Not REQUEST_RAGDOLL_BOUNDS_UPDATE."
}
```
