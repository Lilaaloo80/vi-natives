---
ns: LAW
confidence: rage.tools estimate low
---
## _SUPPRESS_LAW_REACTIONS_TO_PED

```c
// 0x7B8DBF7F6AEE79ED
void _SUPPRESS_LAW_REACTIONS_TO_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E927D0",
 "calls": 69,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 22 of ped law component +0x10; one of the bit 22-25 _SUPPRESS_*_FOR_PED group (23 detection, 24 0x6966, 25 witnesses), called before 0x6966 with the same toggle. Sorts _SUPPRESS_LAW_DETECTION_FOR_PED < x < 0x6966."
}
```
