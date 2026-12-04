---
ns: PROPSET
aliases: ["PLAYER_CLEAR_LAST_VEHICLE"]
confidence: rage.tools estimate low
---
## _MODIFY_OBJECTS_IN_PROP_SET

```c
// 0x91076E7ED67819C1
void _MODIFY_OBJECTS_IN_PROP_SET(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04503FC0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: prop set by id (_DELETE_PROP_SET lookup); per entity calls owner script handler (+0xa8 vf+0x38) vf+0xa0(0x2e, handle) then vf+0x90, as _DELETE_PROP_SET does; reads as release from script ownership. Window Modify.. between neighbours."
}
```
