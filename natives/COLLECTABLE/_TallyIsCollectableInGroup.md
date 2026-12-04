---
ns: COLLECTABLE
confidence: rage.tools estimate low
---
## _TALLY_IS_COLLECTABLE_IN_GROUP

```c
// 0xC4D52EF90A2440C4
BOOL _TALLY_IS_COLLECTABLE_IN_GROUP(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04468980",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: same group record as _TALLY_GET_COLLECTABLES_IN_GROUP (+0x2c8 map), linear search of its item-hash array, true on match; story000 tests an item against five group hashes. Twin sorts right after its getter; TALLY word guessed."
}
```
