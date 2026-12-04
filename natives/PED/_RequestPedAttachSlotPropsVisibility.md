---
ns: PED
aliases: ["_REQUEST_PED_DETACH_PROPS_AT_SLOTS"]
confidence: rage.tools iter2-medium
---
## _REQUEST_PED_ATTACH_SLOT_PROPS_VISIBILITY

```c
// 0xD3DC4A2C27EBE4E7
void _REQUEST_PED_ATTACH_SLOT_PROPS_VISIBILITY(Ped p0, Any* p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C11A30",
 "calls": 10,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Same body as 0x4C1B limited to objects in the attach slots of the hash array (human_left_hand/right_hand, rucksack/duffle back); undone by 0xFF89 _RESET_ATTACH_SLOT_PROPS_VISIBILITY. Sits after 0x4C1B, before 0x7564"
}
```
