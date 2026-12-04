---
ns: PERSCHAR
confidence: rage.tools estimate low
---
## _CLAIM_FORCED_EVENT_PERSCHAR

```c
// 0xE57D5A7C8314EA1C
void _CLAIM_FORCED_EVENT_PERSCHAR(int p0, Entity p1, BOOL p2, BOOL p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x0445C610",
 "calls": 26,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "LOW: appends a perschar filter object (vtable 146622ff0, perschar id) to the per-hash list in robbery-module map 14ab76cf8 and posts a script event to the ped when newly added; 6768 removes a ped, AF22 tests one. Window CHANGE_PLAYER_PED..REQUEST_ADDITIONAL_*."
}
```
