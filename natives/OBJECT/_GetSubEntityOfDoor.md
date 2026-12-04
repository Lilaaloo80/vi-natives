---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_SUB_ENTITY_OF_DOOR

```c
// 0xCE5A199ACE0F5739
Entity _GET_SUB_ENTITY_OF_DOOR(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD3440",
 "calls": 10,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: door record (140686700) -> door object (+0x2C) -> child entity via fragment child vcall 0x238 or linked handle +0x3D0 with an interaction component; returns 2-cell entity. Scripts pass _GET_DOOR_FROM_HASH and set interaction flags on it."
}
```
