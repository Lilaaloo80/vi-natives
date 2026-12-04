---
ns: POPULATION
confidence: rage.tools estimate low
---
## _PLAYABLE_CHARACTER_GET_SAVED_COORDS

```c
// 0x09A6B5209290F4AF
Vector3 _PLAYABLE_CHARACTER_GET_SAVED_COORDS(Any* p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD35C0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 2,
 "evidence": "LOW: placement manager DAT_14a4b9c50 slot 0: returns vec +0x260, writes int +0x2a0 to out; slot-0 twin of 0x42FA; story000 falls back to 0xD067 (computed slot-0 coords) when it is zero."
}
```
