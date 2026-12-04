---
ns: PED
aliases: ["_GET_STAT_CAP_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _GET_STORED_ARMOUR_ON_BODY_PART

```c
// 0xF377EDDFD1720842
float _GET_STORED_ARMOUR_ON_BODY_PART(Ped p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BCEA30",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(ped, part<6): ped's character id, binary search of the stored-character table 1478aba10 (enabled byte), float of 0x18-byte part record; default record 147bdd1d8 shared with _GET_PED_ARMOUR_ON_BODY_PART. Scripts test part 1 <= 0."
}
```
