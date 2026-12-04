---
ns: PED
aliases: ["_GET_IS_PED_MATCHING_DEFINITION", "_GET_IS_PED_ELIGIBLE_FOR_CONTEXT"]
confidence: rage.tools estimate low
---
## _GET_IS_PED_ELIGIBLE_FOR_TRACKED_TYPE

```c
// 0xA1619DB3AB5B9C6B
BOOL _GET_IS_PED_ELIGIBLE_FOR_TRACKED_TYPE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2260",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: 143b292f0 binary-searches the id in ped criteria table 0x1492e2808 (0x38-byte rows) and tests the ped against its flag word (events from player, combat, phone, volumes). shared.cs gates Method_7 on it; vehicle twin 0x97C5. Noun guessed."
}
```
