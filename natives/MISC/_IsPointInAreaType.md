---
ns: MISC
aliases: ["_IS_POINT_IN_PLACE_OF_TYPE"]
confidence: rage.tools estimate low
---
## _IS_POINT_IN_AREA_TYPE

```c
// 0xEF7CC25AAD09B971
BOOL _IS_POINT_IN_AREA_TYPE(Any* p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x0445FE50",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: (&coords, type hash) -> bool: for the local player's registered zones (142b21960) under a registry lock, tests the point against those of the given type; scripts pass Hash Property beside IS_VALID_INTERIOR. Nouns guessed."
}
```
