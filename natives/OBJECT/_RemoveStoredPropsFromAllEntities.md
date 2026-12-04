---
ns: OBJECT
aliases: ["_RESET_ALL_PROP_STORAGE"]
confidence: rage.tools iter2-medium
---
## _REMOVE_STORED_PROPS_FROM_ALL_ENTITIES

```c
// 0x214E627E7B9B21F8
void _REMOVE_STORED_PROPS_FROM_ALL_ENTITIES(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C16370",
 "calls": 19,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Walks the prop-state comp pool DAT_14aad4598 (+0x2c1 bit 3, entity types 2..4) and runs the stored-items release (143bfbba0, as _CLEAR_CARGO_FROM_VEHICLE) with the bool; story scripts pass 1 before an anim scene."
}
```
