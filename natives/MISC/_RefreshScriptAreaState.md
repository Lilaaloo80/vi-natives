---
ns: MISC
confidence: rage.tools estimate low
---
## _REFRESH_SCRIPT_AREA_STATE

```c
// 0xE63049942B4F0B55
void _REFRESH_SCRIPT_AREA_STATE(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04504940",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: resolves the script area, inserts {area id +0x14, bool} once into the hash set at manager 0x149e256f0 +0x30 (grows it, no-op if present); storyhubs passes _GET_SCRIPT_AREA_FROM_NAME_HASH ids with 0. Verb/noun guessed; Reenable..<x<RegisterEntity.."
}
```
