---
ns: PED
aliases: ["_RESET_ATTACHED_PROPS_AT_SLOTS"]
confidence: rage.tools iter2-medium
---
## _RESET_ATTACH_SLOT_PROPS_VISIBILITY

```c
// 0xFF89AC1327885E72
void _RESET_ATTACH_SLOT_PROPS_VISIBILITY(Ped p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C11C30",
 "calls": 20,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Reset twin of 0xD3DC: clears task flag +0x53 bit 0x40 if the held item is listed and calls 141d0b690(comp,2) (clear script requester bit, restore bit23) on each slot object; scripts pass the same hand/back slot arrays"
}
```
