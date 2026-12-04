---
ns: LAW
aliases: ["_SET_EVENT_GROUP_SUBJECT_CHARACTERS", "_SET_EVENT_FACTION_CHARACTER_FLAGS"]
confidence: rage.tools estimate low
---
## _SET_ESCALATION_CHARACTERS

```c
// 0xFC0CDB7461436D3E
void _SET_ESCALATION_CHARACTERS(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15030",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: writes byte +8 of the same faction record (getter _GET_FACTION_HOSTILITY_CHARACTERS); shared.cs ORs 1/2 for jason/lucia into the getter value and writes it back. Same window constraint as 0xAD44; AREA<CHARACTERS<TIME matches exe order."
}
```
