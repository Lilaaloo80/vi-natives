---
ns: PLAYER
aliases: ["_SET_DATA_RECORD_ENABLED", "_SET_INTERACTION_ENTRY_ACTIVE"]
confidence: rage.tools estimate low
---
## _SET_INTERACTION_AREA_ACTIVE

```c
// 0x8D5494F147225499
void _SET_INTERACTION_AREA_ACTIVE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04506350",
 "calls": 120,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: under lock 0x1478afb28 binary-searches the 0x149e44d98 records made by _REGISTER_WORLD_TRIGGER_FROM_STRUCT and writes the bool at +0x94; scripts toggle their stored id. Word forced by SetH..<x<SetInteractionFlag, not the trigger noun."
}
```
