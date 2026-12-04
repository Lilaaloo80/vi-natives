---
ns: LAW
confidence: rage.tools iter2-medium
---
## _FORGET_PED_MEMORY_OF_ENTITY

```c
// 0x308436E3C5EA8917
void _FORGET_PED_MEMORY_OF_ENTITY(Ped p0, Entity p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E84870",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Walks the first ped's 0x180-byte memory records and clears those about the second entity; if none remain it resets crime-report state (callee shared with _MAKE_PED_REPORT_CRIME). robberbankjob calls it per witness with the player."
}
```
