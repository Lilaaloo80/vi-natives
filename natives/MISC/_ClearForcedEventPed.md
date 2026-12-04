---
ns: MISC
confidence: rage.tools estimate low
---
## _CLEAR_FORCED_EVENT_PED

```c
// 0x67680E44A9AF860E
void _CLEAR_FORCED_EVENT_PED(Hash p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0445C790",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: builds a ped filter (vtable 146622fc0, pool handle) and removes it from the hash's list in map 14ab76cf8, dropping the entry when empty; remove twin of _CLAIM_FORCED_EVENT_PERSCHAR, test twin 0xAF22. Robbery cleanup with player ped."
}
```
