---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _SET_ROBBERY_PED_RESPONSE

```c
// 0xD5E67457C2683A11
void _SET_ROBBERY_PED_RESPONSE(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0446A3B0",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: resolves the ped and writes the int as a byte at +0x5ec0 of ped component 0x4a (resolver shared with LAW::_ABSOLVE_PED_BY_FACTION); one introprologue call (player, 4). Sorts between _SET_ROBBERY_FLAGS and _SET_ROBBERY_SAFE_STATE."
}
```
