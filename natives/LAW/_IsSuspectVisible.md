---
ns: LAW
confidence: rage.tools estimate low
---
## _IS_SUSPECT_VISIBLE

```c
// 0xD9B76CBFB7A7D4EB
BOOL _IS_SUSPECT_VISIBLE(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD2310",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns byte +0x244 of the ped law/crime component (ECS slot 0x10, as _GET_PED_CRIMES_ENTRY); +0x245 is _IS_THREATENED. Scripts refuse an interaction offer when true for player or partner. Noun is a guess; window IsSubdued..IsThreatened."
}
```
