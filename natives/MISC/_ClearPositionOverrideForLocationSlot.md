---
ns: MISC
confidence: rage.tools iter2-medium
---
## _CLEAR_POSITION_OVERRIDE_FOR_LOCATION_SLOT

```c
// 0xEBBF995F42C62BAA
void _CLEAR_POSITION_OVERRIDE_FOR_LOCATION_SLOT(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CCE530",
 "calls": 32,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "143cea730 splits the packed {location hash, slot} cell and calls 141bf32b0 with a zero vector, removing that entry from list 0x149e253b0: the clear twin of _OVERRIDE_LOCATION_SLOT_COORDS (same callee). Window CLEAR_PLAYER_FORCED_OPEN_DOOR..CLEAR_SCRIPT_CONTENT"
}
```
