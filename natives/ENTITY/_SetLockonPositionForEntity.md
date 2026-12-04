---
ns: ENTITY
confidence: rage.tools estimate low
---
## _SET_LOCKON_POSITION_FOR_ENTITY

```c
// 0x9F697509DF5DBD25
void _SET_LOCKON_POSITION_FOR_ENTITY(Entity p0, Vector3 p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C157C0",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "LOW: entity types 2..4, targeting comp 0x3B (added when the vector is nonzero) stores 16 bytes at +0x70; twin of _SET_LOCKON_POINT_OFFSET_FOR_ENTITY (+0x60), the handler before it. One perschar call with a stored vector."
}
```
