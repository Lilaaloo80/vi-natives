---
ns: PERSCHAR
aliases: ["_SET_PERSCHAR_METER_VALUE", "_SET_PERSCHAR_RELATIONSHIP_LEVEL"]
confidence: rage.tools estimate low
---
## _SET_PERSCHAR_RELATIONSHIP_SCORE

```c
// 0x33D253FD995F1CE2
void _SET_PERSCHAR_RELATIONSHIP_SCORE(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04507090",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: Jason -> relationship manager +0x180, Lucia -> +0x184, clamped to [0, stat max]; 0x3F29 clears both on level change; fed from _GET_NET_RELATIONSHIP_SCORE. Sorts SetPedShould.. < x < SetPhotoMode.."
}
```
