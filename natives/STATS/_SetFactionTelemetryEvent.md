---
ns: STATS
aliases: ["_SET_FLOW_GROUP_CURRENT", "_SET_FACTION_CURRENT"]
confidence: rage.tools estimate low
---
## _SET_FACTION_TELEMETRY_EVENT

```c
// 0x94A74E5AE05FE832
void _SET_FACTION_TELEMETRY_EVENT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C152B0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: allocates a message (vtable 1463ef5c0) from pool 148568a78 with the hash and appends it to the metric batch 14a922f98 used by STATS metric natives. Scripts send a faction hash (criminal, 0x15EC0179) once per encounter. Noun a guess."
}
```
