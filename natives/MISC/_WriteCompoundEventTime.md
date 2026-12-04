---
ns: MISC
aliases: ["_WRITE_TERRITORY_EVENT_TIME"]
confidence: rage.tools r1-high
---
## _WRITE_COMPOUND_EVENT_TIME

```c
// 0x8BB3AB79D08FB71F
void _WRITE_COMPOUND_EVENT_TIME(Hash p0, Hash p1, Hash p2, int p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x03C186C0",
 "calls": 7,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Finds/appends the 16-byte (compound,key,subKey) record in table 0x147bd1c60 and stores value at +0xc; reader is _READ_COMPOUND_EVENT_TIME and clearer _CLEAR_COMPOUND_EVENT_TIMES, so TERRITORY becomes COMPOUND. Still sorts after WOULD_ENTITY_BE_OCCLUDED."
}
```
