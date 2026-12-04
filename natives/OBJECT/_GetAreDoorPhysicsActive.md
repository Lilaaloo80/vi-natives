---
ns: OBJECT
confidence: rage.tools estimate low
---
## _GET_ARE_DOOR_PHYSICS_ACTIVE

```c
// 0xCFE5547D536660B1
BOOL _GET_ARE_DOOR_PHYSICS_ACTIVE(Any p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03CD09F0",
 "calls": 30,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: door record (140686700) byte +0x37 bit0 = door flag 0x01000000 (+0x34 bit 24), state bit 6 that with 0x800000 and the def bit arms a component refresh; clubheli sets 0x01000000 via _REQUEST_SET_DOOR_FLAGS when false. Noun kept."
}
```
