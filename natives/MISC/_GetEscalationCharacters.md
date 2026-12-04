---
ns: MISC
aliases: ["_GET_FACTION_HOSTILITY_CHARACTERS"]
confidence: rage.tools estimate low
---
## _GET_ESCALATION_CHARACTERS

```c
// 0x6FE0A6811EB17395
int _GET_ESCALATION_CHARACTERS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0ABF0",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: byte +8 of faction record, written by _SET_ESCALATION_CHARACTERS (0xFC0C); shared.cs ORs jason=1/lucia=2 into it and writes back. Renamed from EVENT_FACTION_CHARACTER_FLAGS to share the setter trio's noun; fits GetEntityVelocity<x<GetFaction."
}
```
