---
ns: LAW
confidence: rage.tools estimate low
---
## _SUPPRESS_WITNESS_REPORTS_FOR_PED

```c
// 0x69669A8B7D0EE1ED
void _SUPPRESS_WITNESS_REPORTS_FOR_PED(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03E92830",
 "calls": 28,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 24 of ped law component +0x10; always called right after 0x7B8D on the same ped and toggle; bit 25 sibling is _SUPPRESS_WITNESSES_FOR_PED, next in sort order. Window SUPPRESS_CRIME_THIS_FRAME..UNPIN_INTERIOR."
}
```
