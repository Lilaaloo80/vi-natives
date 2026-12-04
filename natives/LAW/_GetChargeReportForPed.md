---
ns: LAW
aliases: ["_GET_CHARGES_FOR_PED"]
confidence: rage.tools estimate low
---
## _GET_CHARGE_REPORT_FOR_PED

```c
// 0x69AA41189543AF68
void _GET_CHARGE_REPORT_FOR_PED(Ped p0, Any* p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03E84E00",
 "calls": 4,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: ped wanted component (SharedBy31 as _GET_NUM_LAW_PURSUERS); picks record +0x15e0 or +0x1460 by bool and copies type/coords/flags into a crime struct; robbery scripts then fill fields for REPORT_CRIME. Noun 'charge report' guessed; must sort < GetCoords."
}
```
