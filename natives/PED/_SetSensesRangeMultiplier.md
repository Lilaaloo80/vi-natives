---
ns: PED
confidence: rage.tools estimate low
---
## _SET_SENSES_RANGE_MULTIPLIER

```c
// 0x44BEF7812CAA1D0E
BOOL _SET_SENSES_RANGE_MULTIPLIER(Ped p0, float p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BDB6E0",
 "calls": 9,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: if value <= global max writes it to +0x1574 and +0x1578 of ped comp 0x25 (beside +0x1570 accuracy-vs-player) and returns true. Scripts pass 3.0/1.0/0.5/0.1 with flee/combat setup. Noun unproven."
}
```
