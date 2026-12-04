---
ns: LAW
aliases: ["_SET_FLOW_GROUP_STARTED", "_SET_FACTION_DISCOVERED"]
confidence: rage.tools iter2-medium
---
## _SET_FOUND_FACTION

```c
// 0xC6C58556C9D87144
void _SET_FOUND_FACTION(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C15350",
 "calls": 7,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Faction record (same table as _SET_FOUND_FACTION_TIME_CLEARED/_CLEAR_RETALIATION_FOR_FACTION): sets byte +0 once and posts event 0x228 subtype 0. Scripts call it with kingfishers after 0xFB1B reports 0. Sorts after _SET_FOUND_FACTION_TIME_CLEARED."
}
```
