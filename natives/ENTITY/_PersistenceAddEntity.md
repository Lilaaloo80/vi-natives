---
ns: ENTITY
aliases: ["_PED_WAS_SPAWNED_BY_PERSCHAR", "_PLAY_ENTITY_FOCUS_TRANSITION"]
confidence: rage.tools estimate low
---
## _PERSISTENCE_ADD_ENTITY

```c
// 0x47923DFE602C8727
BOOL _PERSISTENCE_ADD_ENTITY(Entity p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BD3480",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: raw 2-cell id (not resolved), 2nd arg unused; builds a record (142655130, flags 0xff4000) and find-or-inserts it into the GUID registry under lock 14a9ec910 that 0xB801/0x3CF6 clear; true if id non-zero. RDR2 PERSISTENCE_ADD_* analogue guessed."
}
```
