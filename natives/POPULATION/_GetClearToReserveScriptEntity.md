---
ns: POPULATION
aliases: ["_GET_CLEAR_TO_CREATE_ENTITY", "_GET_COMBINED_PED_POOL_HAS_ROOM"]
confidence: rage.tools estimate low
---
## _GET_CLEAR_TO_RESERVE_SCRIPT_ENTITY

```c
// 0x1F6B8D1CC1523151
BOOL _GET_CLEAR_TO_RESERVE_SCRIPT_ENTITY();
```

## Return value

## Research
```json
{
 "rva": "0x044FED70",
 "calls": 3,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: one-entity form of 0xC576 (same 100-entry budget: 0x14a4aca50 + [0x14a922f10]+0x64 + 1 < 101); vehicle async create checks the same counter, so not ped-only; scripts AND it with _GET_IS_ROOM_IN_PED_POOLS. GetCgoffset<x<GetCoords.."
}
```
