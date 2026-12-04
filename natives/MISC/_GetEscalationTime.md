---
ns: MISC
aliases: ["_GET_FACTION_HOSTILITY_TIME"]
confidence: rage.tools estimate low
---
## _GET_ESCALATION_TIME

```c
// 0x9DE59DC1E06795F6
int _GET_ESCALATION_TIME(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0AC50",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: dword +4 of faction record, written by _SET_ESCALATION_TIME (seconds since base year), -1 by _SET_FOUND_FACTION_TIME_CLEARED; shared.cs adds 72 h to it as an expiry. Renamed from EVENT_FACTION_TIME to match setter noun; window ok."
}
```
