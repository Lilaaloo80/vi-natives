---
ns: LAW
aliases: ["_ARE_ANY_LAW_PEDS_INVESTIGATING"]
confidence: rage.tools iter1-medium
---
## _SUPPRESS_LAW_DETECTION_FOR_PED

```c
// 0xD8FBD72A131C3CB4
void _SUPPRESS_LAW_DETECTION_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E92770",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03E92770->0x03E94EE0 resolves ped and sets bit 23 of ped law component +0x10 flags (void 3/0, not RDR3 0/1 query _ARE_ANY_LAW_PEDS_INVESTIGATING). Toggled with bits 22/24/25 right after SUPPRESS_CRIME_THIS_FRAME (0x03E926E0) before _SUPPRESS_LAW_REACTIONS_TO_PED. [RDR2 same native: _ARE_ANY_LAW_PEDS_INVESTIGATING] [R"
}
```
