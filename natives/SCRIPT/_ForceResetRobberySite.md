---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _FORCE_RESET_ROBBERY_SITE

```c
// 0xEF59D745E01C1081
void _FORCE_RESET_ROBBERY_SITE(Hash p0, BOOL p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04468D70",
 "calls": 67,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Site hash 0 resets every loaded robbery site (list 0x14ab767f0); else finds the site in table 0x14ab76980 and resets doors and optionally its area (+0x1a0, radius +0x1d0). Sorts before _GET_ENTITY_FIX.."
}
```
