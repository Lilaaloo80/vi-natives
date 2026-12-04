---
ns: LAW
aliases: ["_SET_EVENT_GROUP_TIME", "_SET_EVENT_FACTION_TIME"]
confidence: rage.tools estimate low
---
## _SET_ESCALATION_TIME

```c
// 0x4390F967CB756C77
void _SET_ESCALATION_TIME(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15080",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: writes dword +4 of the faction record (getter _GET_FACTION_HOSTILITY_TIME, set to -1 by _SET_FOUND_FACTION_TIME_CLEARED); caller passes CLOCK::_GET_SECONDS_SINCE_BASE_YEAR(). Third of the AREA/CHARACTERS/TIME setter trio."
}
```
