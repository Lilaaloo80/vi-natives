---
ns: MISC
confidence: rage.tools iter2-medium
---
## _GET_ESTATE_OWNER_CHARACTERS

```c
// 0x53C4A60D683DA651
Any _GET_ESTATE_OWNER_CHARACTERS(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x0445DF70",
 "calls": 22,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Estate hash -> record with u32 count +4 / array +8 copied into a hash array (class 0xFB9ED3D4); 22 sites loop it against _GET_PLAYER_CHARACTER_HASH(GET_PLAYER_INDEX()). Sorts after _GET_ESTATE_OF_GROUP, before 0DA3"
}
```
