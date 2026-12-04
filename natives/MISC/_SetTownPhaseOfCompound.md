---
ns: MISC
aliases: ["_SET_TOP_PRIORITY_COMPOUND_STATE"]
confidence: rage.tools estimate low
---
## _SET_TOWN_PHASE_OF_COMPOUND

```c
// 0x77949F0967B23000
void _SET_TOWN_PHASE_OF_COMPOUND(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C16620",
 "calls": 123,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: finds the hash in the compound's state list, refuses if current state +0x58 (read by _IS_TOP_STATE_OF_COMPOUND) has higher priority, else stores it and posts an event. Must sort after _SET_TOTAL_OF_TERRITORY_STAT, so not TOP_STATE."
}
```
