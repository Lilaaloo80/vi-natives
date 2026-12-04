---
ns: LAW
aliases: ["_SET_EVENT_GROUP_STATE"]
confidence: rage.tools r3-medium
---
## _SET_ESCALATION_AREA

```c
// 0xAD448C4FA59E71C8
void _SET_ESCALATION_AREA(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C14FE0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Writes dword +0xC of the faction record that getter _GET_ESCALATION_AREA (0x29D2) reads; setter siblings 0xFC0C (+0x8) and 0x4390 (+0x4) are _SET_ESCALATION_*. Renamed from EVENT_FACTION, which sorted after them; SetEntityVisible<x<SetEscalationCharacters."
}
```
