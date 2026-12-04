---
ns: MISC
aliases: ["_ARE_ALL_COMPOUND_ACTIVITIES_COMPLETE"]
confidence: rage.tools iter2-medium
---
## _ARE_ALL_TASKS_OF_COMPOUND_COMPLETE

```c
// 0xB55A9FF9567B7181
BOOL _ARE_ALL_TASKS_OF_COMPOUND_COMPLETE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C05920",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "task count (+0xb8) nonzero and equals the number of tasks passing the completed test shared with _GET_COMPOUND_NUM_COMPLETED_TASKS; scripts advance stage 0->1 on it. Window ApplyForceToEntity<X<AttachEntityToEntityPhysically."
}
```
